# SalaryStructure architecture

SalaryStructure is a single-process Win32 console program (Visual Studio 2008). An operator types one employee's name, amount, calculation basis, grade, and whether the amount is monthly. The program builds a compensation breakdown and appends an annexure to a CSV file named after the employee.

There is no network, database, queue, or separate service. The design is an in-process orchestrator, three grade classes, and a shared salary model.

## Context

```mermaid
flowchart LR
  operator[Console operator]
  app["SalaryStructure.exe"]
  csvFile["employeeName.csv"]

  operator -->|"name, amount, basis, grade, monthly flag"| app
  app -->|"append compensation annexure"| csvFile
```

`CSV_DEFAULT_PATH` in `core.cpp` is an empty string, so the file is created in the process working directory. `vWriteToFile` opens it with `fopen(..., "a")` and returns without writing if the open fails. Job title, grade, and reporting manager are written as blank columns.

## Source layout

| File | Role |
| --- | --- |
| `main.cpp` | Console prompts, choice macros, owns `CSalaryCore` |
| `core.h` / `core.cpp` | Input record, grade factory, CSV annexure writer |
| `SalaryStructure.h` / `SalaryStructure.cpp` | Salary interface, shared formulas, norms and result records |
| `CGradeOne.*` | Senior executive and assistant manager |
| `CGradeTwo.*` | Junior executive |
| `CGradeThree.*` | Assistant supervisor and supervisor |
| `SalaryStructure.sln` / `SalaryStructure.vcproj` | Win32 console, Debug and Release |

Include direction:

```mermaid
flowchart TD
  mainCpp["main.cpp"] --> coreH["core.h"]
  coreCpp["core.cpp"] --> coreH
  coreH --> gradeOneH["CGradeOne.h"]
  coreH --> gradeTwoH["CGradeTwo.h"]
  coreH --> gradeThreeH["CGradeThree.h"]
  gradeOneH --> modelH["SalaryStructure.h"]
  gradeTwoH --> modelH
  gradeThreeH --> modelH
  modelCpp["SalaryStructure.cpp"] --> modelH
  gradeOneCpp["CGradeOne.cpp"] --> gradeOneH
  gradeTwoCpp["CGradeTwo.cpp"] --> gradeTwoH
  gradeThreeCpp["CGradeThree.cpp"] --> gradeThreeH
```

## Type model

`ISalaryStructure` is the pure interface. `AbstractSalaryStructure` implements the three structuring entry points and holds `EMPBASICNORMS` plus `EMPDATA`. Each grade class implements `structureSalaryComponent` and `getEmployeeData`. `CSalaryCore` depends only on the abstract type and picks a concrete grade in `getInstance`.

```mermaid
classDiagram
  class ISalaryStructure {
    <<interface>>
    +getEmployeeData(ptrEmpData)
    +structureSalaryComponent(empAmount, calcViaType)
    +salaryStructuringViaGross()
    +salaryStructuringViaCTC()
    +salaryStructuringViaNetPay()
  }

  class AbstractSalaryStructure {
    +salaryStructuringViaGross()
    +salaryStructuringViaCTC()
    +salaryStructuringViaNetPay()
    +empBasicNorms
    +empData
  }

  class CGradeOne
  class CGradeTwo
  class CGradeThree

  class CSalaryCore {
    +doStructuringOfSalary()
    +printSalaryComponent()
    -getInstance() AbstractSalaryStructure
    -vWriteToFile()
    -vWriteData()
    -calcChoice()
    +executiveInputDetails
    +empObj
  }

  class EMPINPUTDETAILS {
    +execName
    +execGradeType
    +calcViaType
    +isCalOnMonthlyBasis
    +execAmount
  }

  class EMPBASICNORMS {
    +vInitializeBasicNorms(isCalOnMonthlyBasis)
    +calculationChoosen
    +salary ranges and tax bands
    +MRI by grade
    +conveyanceAllowance
    +employeeBonus
  }

  class EMPDATA {
    +employeeName
    +basic HRA special conveyance gross
    +MRI employerPF employeePF gratuity bonus
    +CTC netSalary
    +employerESI employeeESI professionalTax
  }

  ISalaryStructure <|-- AbstractSalaryStructure
  AbstractSalaryStructure <|-- CGradeOne
  AbstractSalaryStructure <|-- CGradeTwo
  AbstractSalaryStructure <|-- CGradeThree
  CSalaryCore o-- AbstractSalaryStructure : empObj
  CSalaryCore *-- EMPINPUTDETAILS
  AbstractSalaryStructure *-- EMPBASICNORMS
  AbstractSalaryStructure *-- EMPDATA
```

`UDT` is `double`. Grade and basis constants live in the headers:

| Constant | Value | Meaning |
| --- | --- | --- |
| `GRADE_ONE` / `GRADE_TWO` / `GRADE_THREE` | 1 / 2 / 3 | Which concrete class `getInstance` constructs |
| `CALCULATE_VIA_GROSS` | 11 | Amount is gross; components are derived |
| `CALCULATE_VIA_CTC` | 12 | Amount is stored as CTC; structuring body is empty |
| `CALCULATE_VIA_NETPAY` | 13 | Amount is stored as net pay; structuring body is empty |

## Runtime flow

`main` maps the numeric menu with `CALC_VIA` and `GRADE_TYPE`. Choice `1` and `2` select gross/CTC or grade one/two. Any other number becomes net pay or grade three. `Y` or `y` means the amount is monthly; any other character means yearly.

```mermaid
sequenceDiagram
  participant Operator
  participant Main as main
  participant Core as CSalaryCore
  participant Grade as CGradeOne or Two or Three
  participant Csv as employeeName.csv

  Operator->>Main: name, amount, basis, grade, monthly flag
  Main->>Main: EMPINPUTDETAILS via CALC_VIA and GRADE_TYPE
  Main->>Core: new CSalaryCore
  Core->>Core: getInstance
  Core->>Grade: constructor
  Grade->>Grade: vInitializeBasicNorms
  Grade->>Grade: copy name, conveyance, MRI, bonus
  Main->>Core: doStructuringOfSalary
  Core->>Grade: structureSalaryComponent(amount, calcViaType)
  alt CALCULATE_VIA_GROSS
    Grade->>Grade: set gross, then salaryStructuringViaGross
  else CALCULATE_VIA_CTC
    Grade->>Grade: set CTC, then empty salaryStructuringViaCTC
  else CALCULATE_VIA_NETPAY
    Grade->>Grade: set net pay, then empty salaryStructuringViaNetPay
  end
  Main->>Core: printSalaryComponent
  Core->>Grade: getEmployeeData
  Core->>Csv: vWriteData annexure, monthly and annual columns
  Main->>Core: delete, which deletes the grade object
```

`getInstance` returns null only when `execGradeType` is outside 1..3. The console macros never produce that value. A caller that constructs `EMPINPUTDETAILS` with another grade would leave `empObj` null, and `doStructuringOfSalary` would dereference it.

## Gross calculation

`salaryStructuringViaGross` in `SalaryStructure.cpp` is the only path that fills the breakdown. CTC and net-pay overrides are empty function bodies. The console text already says those two menu choices are not implemented; selecting them still stores the typed amount on `employeeCTC` or `employeeNetSalary` and leaves the other fields at constructor defaults.

Norms are scaled by `calculationChoosen`: `1` when the operator said the amount is monthly, `12` otherwise. Component amounts are then in the same unit as the typed amount. `calcChoice` expands the CSV columns: a monthly input is multiplied by 12 for the annual column; a yearly input is divided by 12 for the monthly column.

```mermaid
flowchart TD
  startNode[Gross amount on employeeGrossSalary]
  basic[Basic = 40 percent of gross]
  hra[HRA = 50 percent of basic]
  pf[Employer PF and employee PF = 12 percent of basic each]
  gratuity[Gratuity = 4.81 percent of basic]
  special[Special allowance = gross minus basic, HRA, and conveyance]
  tax{Gross vs professional-tax bands}
  highTax[Tax = high band]
  midTax[Tax = medium band]
  lowTax[Tax = 0]
  esi{Gross at or under ESI ceiling}
  esiOn[Employer ESI and employee ESI from gross, MRI set to 0]
  esiOff[ESI stays 0, MRI stays at the grade amount]
  ctc[CTC = gross + employer ESI + MRI + employer PF + gratuity + bonus]
  net[Net = gross minus employee ESI, professional tax, and employee PF]

  startNode --> basic --> hra --> pf --> gratuity --> special --> tax
  tax -->|"gross >= medium band"| highTax
  tax -->|"low band <= gross < medium band"| midTax
  tax -->|below low band| lowTax
  highTax --> esi
  midTax --> esi
  lowTax --> esi
  esi -->|yes| esiOn --> ctc
  esi -->|no| esiOff --> ctc
  ctc --> net
```

Rates and bands, before the monthly/yearly scale (`calculationChoosen`):

| Item | Rule in code |
| --- | --- |
| Basic | `gross * 40 / 100` |
| HRA | `basic * 50 / 100` |
| Employer PF and employee PF | `basic * 12 / 100` each |
| Gratuity | `basic * 481 / 10000` |
| Special allowance | `gross - (basic + HRA + conveyance)` |
| Professional tax, gross `>= 15000 * scale` | `200 * scale` |
| Professional tax, gross `>= 10000 * scale` and below the medium band | `150 * scale` |
| Professional tax, below the low band | `0` |
| ESI ceiling | `15000 * scale` |
| Employer ESI, when gross is within the ceiling | `gross * 475 / 10000` |
| Employee ESI, when gross is within the ceiling | `gross * 175 / 10000` |
| Medical reimbursement | Grade amount, forced to `0` when ESI applies |

The source comment on the employer-ESI assignment says "Employee Contribution" for both ESI lines. The fields written are `employeeEmployerESI` (`475/10000`) and `employeeEmployeeESI` (`175/10000`).

Grade constructors all copy conveyance and bonus from the norms, then set a grade-specific medical reimbursement. ESI handling can later clear that reimbursement.

| Grade | Class | Roles named in `core.h` | Monthly MRI | Monthly conveyance | Monthly bonus |
| --- | --- | --- | --- | --- | --- |
| 1 | `CGradeOne` | Senior executive and assistant manager | 1250 | 800 | 350 |
| 2 | `CGradeTwo` | Junior executive | 800 | 800 | 350 |
| 3 | `CGradeThree` | Assistant supervisor and supervisor | 500 | 800 | 350 |

Yearly mode multiplies each of those norms by 12 inside `vInitializeBasicNorms`.

## Annexure contents

`vWriteData` writes a fixed "ANNEXURE 1 / COMPENSATION AND BENEFITS FITMENT" block:

- Salary lines: basic, HRA, special allowance, conveyance, gross
- Benefits: ESI when medical reimbursement is 0, otherwise medical reimbursement; then provident fund, gratuity, bonus
- Cost to company
- Net-pay deductions: employee ESI, employee PF, professional tax, and their sum beside net salary

The benefits section prints either employer ESI or medical reimbursement, because the gross path treats them as mutually exclusive. Both values still exist on `EMPDATA`.
