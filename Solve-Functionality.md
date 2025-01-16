# Solve Functionality

## Overview

The **Solve** functionality of Tungsten enables users to solve mathematical equations for a variable directly within Neovim. By leveraging WolframScript, Tungsten processes LaTeX-formatted equations and returns their solutions, facilitating a seamless computational experience within your writing environment.

## Commands

### `:TungstenSolve`

  - **Purpose:**

    Solves a **single equation** for a specified variable.

  - **Usage:**

    1. **Select the Equation:**

      - Enter Visual mode by pressing `v` or `V`.
      - Higlight the LaTeX-formatted equation you wish to solve for a variable.

    2. **Execute the Command:**

      - Run `:TungstenSolve`.

  - **Example:**

    **Input Selection:**

    ```latex
    x^2 - 5x + 6 = 0, x
    ```

    **After Execution:**

    ```latex
    x^2 - 5x + 6 = 0, x
    x \to 2, x \to 3
    ```


### `:TungstenSolveSystem`

  - **Purpose:**

    Solves a **system of equations** for specified variables.

  - **Usage:**

    1. **Select the System of Equations:**

      - Enter Visual mode by pressing `v` or `V`.
      - Higlight the LaTeX-formatted system of equations you wish to solve for the specified variables.

    2. **Execute the Command:**

      - Run `:TungstenSolveSystem`.

  - **Example:**

    **Input Selection:**

    ```latex
    2x + 3y = 6, x - 7 = 2, x, y
    ```

    **After Execution:**

    ```latex
    2x + 3y = 6, x - 7 = 2, x, y
    x = 2, y = 0
    ```

## Expected Syntax

  - **LaTeX-Formatted Equations:**
    The selected text should consist of valid LaTeX-formatted mathematical equations. For systems of equations separate each equation with a `,`.

  - **Supported Features:**

    - **Single Equations:**
      ```latex
      [EXPRESSION] = [EXPRESSION], [VARIABLE]
      ```

    - **Systems of Equations:**
      ```latex
      [EXPRESSION] = [EXPRESSION], [EXPRESSSION] = [EXPRESSION], ..., [VARIABLE_1], [VARIABLE_2], ...
      ```


## Usage Examples

### Solving a single equation

  1. **Select Equation:**

    ```latex
    \sqrt{x} = y, x
    ````

  2. **Run Command:**

    ```vim
    :TungstenSolve
    ```

  3. **Result:**

    ```latex
    \sqrt{x} = y, x
    x = y^2
    ```

### Solving a system of equations

  1. **Select Equation:**

    ```latex
    3x + 2y = 12, x - y = 1, x, y
    ````

  2. **Run Command:**

    ```vim
    :TungstenSolveSystem
    ```

  3. **Result:**

    ```latex
    3x + 2y = 12, x - y = 1, x, y
    x = 3, y = 2
    ```

## Troubleshooting
  - **WolframScript Not Found:**

    - **Issue:**
      `WolframScript` or the Wolfram Engine is not installed or not accessible in your system's PATH.

    - **Solution:**
      Install `WolframScript`and the Wolfram Engine from [Wolfram Engine Download](https://www.wolfram.com/engine/) and ensure it's added to your PATH.

  - **Malformed LaTeX Expressions**

    - **Issue:**
      The selected LaTeX expression contains syntax errors or unsupported macros.

    - **Solution:**
      Verify the LaTeX syntax and ensure all macros used are supported by Tungsten's preprocessing.

  - **Asynchronous Evaluation Failures:**

    - **Issue:**
      Evaluations do not return or display error messages

    - **Solution:**
      - Enable debug mode by setting `DEBUG = true` in ùtils.lua`to view detailed logs.
      - Check Neovim's message area for error outputs

## Additional Information
  - **Customization:**
    - You can customize preprocessing rules by modifying the `preprocess_equation` function in `utils.lua`.
    - We are working on making an integrated feature to allow for easier customization of syntax. 

  - **Contribution:**
    - For enhancements or bug reports, please visit the [Tungsten GitHub Repository](https://github.com/B1gum/Tungsten).
