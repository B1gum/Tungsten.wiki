# Simplify Functionality

## Overview
The **Simplify** functionality of Tungsten enables users to simplify LaTeX-formatted mathematical expressions directly within Neovim. By leveraging WolframScript, Tungsten processes complex equations and returns their simplified forms, enhancing readability and understanding.

## Commands

### `:TungstenSimplify`

  - **Purpose:**
    Performs a **symbolic computation** of the selectied LaTeX-formatted mathematical expression.

  - **Usage:**
    1. **Select the Expression:**
        - Enter Visual mode by pressing `v` or `V`.
        - Highlight the LaTeX-formatted expression you wish to simplify
    2. **Execute the Command:**
        - Run `:TungstenSimplify``

  - **Example:**

    **Input Selection:**
    ```latex
    \frac{2x^2 + 4x}{2x}
    ```

    **After Execution:**
    ```latex
    \frac{2x^2 + 4x}{2x} = x + 2
    ```

### `:TungstenSimplifyNumeric`

  - **Purpose:**
    Performs a **symbolic computation** of the selectied LaTeX-formatted mathematical expression. Note: This functionality may be removed if no major use case for `:TungstenSimplifyNumeric` as opposed to `:TungstenAutoEvalNumeric`

  - **Usage:**
    1. **Select the Expression:**
        - Enter Visual mode by pressing `v` or `V`.
        - Highlight the LaTeX-formatted expression you wish to simplify
    2. **Execute the Command:**
        - Run `:TungstenSimplifyNumeric``

  - **Example:**

    **Input Selection:**
    ```latex
    \sin^2\left(\frac{\pi}{4}\right) + \cos^2\left(\frac{\pi}{4}\right)
    ```

    **After Execution:**
    ```latex
    \sin^2\left(\frac{\pi}{4}\right) + \cos^2\left(\frac{\pi}{4}\right) = 1
    ```

## Expected Syntax

  - **LaTeX-Formatted Expressions:**

    The selected text should be a valid LaTeX-formatted mathematical expression. Tungsten preprocess these expressions to convert them into a format compatible with WolframScript for simplification.

  - **Supported Features:**

    - **Fractions:**

      ```latex
      \frac{numerator}{denominator}
      ```

    - **Trigonometric Functions:**

      ```latex
      \sin, \cos, \tan
      ```

    - **Exponents and Powers:**

      ```latex
      x^2, x^{n}
      ```

    - **Basic Arithmetic Operations:**

      ```latex
      +, -, \cdot
      ```

    - **Roots and Logarithms:**

      ```latex
      \sqrt, \ln, \log
      ```

    - **Constants:**

      ```latex
      \pi, e
      ```

## Usage Examples

### Symbolic simplification

  1. **Select Expression:**

    ```latex
    \frac{3x^3 - 6x^2}{3x}
    ```

  2. **Run Command:**

    ```vim
    :TungstenSimplify
    ```

  3. **Result:**

    ```latex
    \frac{3x^3 - 6x^2}{3x} = x^2 - 2x
    ```

### Numerical simplification

  1. **Select Expression:**

    ```latex
    \sqrt{16} + \ln(e^2)
    ```

  2. **Run Command:**

    ```vim
    :TungstenSimplifyNumeric
    ```

  3. **Result:**

    ```latex
    \sqrt{16} + \ln(e^2) = 6
    ```

### Simplifying Trigonometric Expressions

  1. **Select Expression:**

    ```latex
    \sin^2\theta + \cos^2\theta
    ```

  2. **Run Command:**

    ```vim
    :TungstenSimplify
    ```

  3. **Result:**

    ```latex
    \sin^2\theta + \cos^2\theta = 1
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