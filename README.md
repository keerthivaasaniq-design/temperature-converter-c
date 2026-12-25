# Temperature Converter (Celsius–Fahrenheit)

A menu-driven C program that converts temperatures between Celsius and Fahrenheit using `if`, `else if` and `else` statements.

**Course:** 26GE005 – Problem Solving Using C (Mini Project)
**Institution:** Bannari Amman Institute of Technology, Sathyamangalam
**Department:** Electronics and Communication Engineering
**Academic year:** 2026–27, Semester I

## Formulas

- Celsius to Fahrenheit: `F = (C × 9/5) + 32`
- Fahrenheit to Celsius: `C = (F − 32) × 5/9`

## Requirements

- A C compiler such as GCC
- Windows, Linux or macOS

## Source code

Save this as `temperature_converter.c`:

```c
#include <stdio.h>

int main()
{
    int choice;
    float temperature, result;

    printf("TEMPERATURE CONVERTER\n");
    printf("1. Celsius to Fahrenheit\n");
    printf("2. Fahrenheit to Celsius\n");
    printf("Enter your choice (1 or 2): ");
    scanf("%d", &choice);

    printf("Enter the temperature: ");
    scanf("%f", &temperature);

    if (choice == 1)
    {
        result = (temperature * 9.0 / 5.0) + 32.0;
        printf("%.2f Celsius = %.2f Fahrenheit\n",
               temperature, result);
    }
    else if (choice == 2)
    {
        result = (temperature - 32.0) * 5.0 / 9.0;
        printf("%.2f Fahrenheit = %.2f Celsius\n",
               temperature, result);
    }
    else
    {
        printf("Invalid choice. Please select 1 or 2.\n");
    }

    return 0;
}
```

## How to run

```bash
gcc temperature_converter.c -o temperature_converter
./temperature_converter
```

On Windows, run `temperature_converter.exe` instead of the second command.

## Sample output

```
TEMPERATURE CONVERTER
1. Celsius to Fahrenheit
2. Fahrenheit to Celsius
Enter your choice (1 or 2): 1
Enter the temperature: 25
25.00 Celsius = 77.00 Fahrenheit
```

## Limitations

- Performs one conversion per run
- Does not validate non-numeric input
- Asks for a temperature even if the menu choice is invalid

## Team

| Name | Register number | Contribution |
|---|---|---|
| Keerthivaasan N | 7376261EC245 | Problem definition, algorithm and program design |
| Mahizharasan M | 7376261EC277 | C coding, formula verification and testing |
| Kishankumar VS | 7376261EC253 | Report preparation, sample outputs and proofreading |

**Course faculty:** Ramalakshmi S
