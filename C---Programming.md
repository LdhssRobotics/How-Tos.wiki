## C++ conventions for objects, methods, and variables

For consistency with FRC library software, we utilize the same [C++ conventions](http://wpilib.screenstepslive.com/s/4485/m/13810/l/145323-c-conventions-for-objects-methods-and-variables):


| Type of name        | Naming Rule                                   | Examples                   |
| :------------------ |:----------------------------------------------|:---------------------------|
| **Class name**      | Initial capital *CamelCase*<sup>1</sup>.<br>Acronyms all-caps.  | `Robot`, <br>`PWM`    |
| **Method name**     | Initial capital CamelCase.                    | `StartCompetition`,<br>`DoWork` |
| **Member variable** | `m_` followed by member variable name,<br>initial lower CamelCase. | `m_deleteSpeedControllers` |
| **Local variable**  | Initial lower CamelCase                       | `targetAngle`              |
| **Macro**           | All caps, spaced with `_`.                    | `DISALLOW_COPY_AND_ASSIGN` |