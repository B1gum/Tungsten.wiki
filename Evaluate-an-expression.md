# Evaluate Functionality

## Overview
The **Evaluate** functionality of Tungsten is implemented by two seperate commands: `:TungstenAutoEval` and `:TungstenAutoEvalNumeric`. These commands allow users to evaluate LaTeX-formatted equations either symbolically or numerically. Both commands work by visually selecting an expression written in standard LaTeX syntax in Neovim and then executing the command, after which Tungsten automatically appends an equals sign (`=`) and the result.

  - Example:

  **Input-selection:**
  ```latex
  2 \cdot 2
  ```

  **After execution:**
  ```latex
  2 \cdot 2 = 4
  ```

## Extent of functionality and expected syntax
Currently the plugin supports evaluation of the following mathematical constructs:
  - Simple Arithmetic Expressions
  - Ordinary Derivatives
  - Partial Derivatives
  - Integrals
  - Limits
  - Summations

For all of the above, the result can be outputted either analytically or numerically depending on whether the user runs `:TungstenAutoEval`(analytical solution) or `:TungstenAutoEvalNumeric` (numerical solution).


### Simple Arithmetic Expressions
You can evaluate expressions containing any of the following LaTeX commands:
  - `\sin`
  - `\cos`
  - `\tan`
  - `\exp`
  - `\ln` (log base e)
  - `\log` (log base 10)
  - `\pi`
  - `\sqrt`
  - `\cdot`

  - Example:

  **Input-selection:**
  ```latex
  \sin \left( \frac{\pi}{2} \right)
  ```

  **After execution:**
  ```latex
  \sin \left( \frac{\pi}{2} \right) = 1
  ```

### Ordinary Derivatives
Ordinary derivatives can be evaluated using the following syntax. Replace `[VARIABLE]` with the variable of differentiation and `[EXPRESSION]` with the expression to differentiate
  ```latex
  \frac{\mathrm{d}}{\mathrm{d}[VARIABLE]} [EXPRESSION]
  ```

  - Example:

  **Input-selection:**
  ```latex
  \frac{\mathrm{d}}{\mathrm{d}x} 2x^2
  ```

  **After execution:**
  ```latex
  \frac{\mathrm{d}}{\mathrm{d}x} 2x^2 = 4x
  ```


### Partial Derivatives
Partial derivatives are supported with the following syntaxes
  ```latex
  \frac{\partial^n}{\partial [VARIABLE]^n} [EXPRESSION]
  \frac{\partial^n}{\partial [VARIABLE]^n} ([EXPRESSION])
  \frac{\partial}{\partial [VARIBALE]} [EXPRESSION]
  \frac{\partial}{\partial [VARIABLE]} ([EXPRESSION])
  ```

#### Example of single partial derivative:

  **Input-selection:**
  ```latex
  \frac{\partial}{\partial x} x^3 \cdot \sin(y)
  ```

  **After execution:**
  ```latex
  \frac{\partial}{\partial x} x^3 \cdot \sin(y) = 3x^2 \cdot \sin(y)
  ```


#### Example of multiple partial derivative:

  **Input-selection:**
  ```latex
  \frac{\partial^2}{\partial x^2} x^3 \cdot \sin(y)
  ```

  **After execution:**
  ```latex
  \frac{\partial^2}{\partial x^2} x^3 \cdot \sin(y) = 6x \cdot \sin(y)
  ```



### Integrals
Integrals are supported with the following syntaxes

  ```latex
  \int_{[LOWER BOUND]}^{[UPPER BOUND]} [EXPRESSION] \, \mathrm{d}[VARIABLE]  
  \int_[LOWER BOUND]^[UPPER BOUND] [EXPRESSION] \, \mathrm{d}[VARIABLE]
  \int_{[LOWER BOUND]}^{[UPPER BOUND]} [EXPRESSION] \. d[VARIABLE]
  ```

In general it is possible to write `\int` with curly braces around either of the bounds or none followed by the `[EXPRESSION]` to integrate. This is then (optionally) followed by any of the standard LaTeX spacing macros (`\,`, `\.`, `\:`, `\;`, or `\!`) followed by either `d[VARIABLE]` or `\mathrm{d}[VARIABLE]`.

  - Example:
  **Input-selection:**
  ```latex
  \int_{0}^{1} x^2 \, \mathrm{d}x
  ```

  **After execution:**
  ```latex
  \int_{0}^{1} x^2 \, \mathrm{d}x = \frac{1}{3}
  ```


### Limits
Limits are supported with the following syntax

  ```latex
  \lim_{[VARIABLE] \to [LIMIT]} [EXPRESSION]
  ```

  - Example:
  **Input-selection:**
  ```latex
  \lim_{x \to \infty} \frac{1}{x}
  ```

  **After execution:**
  ```latex
  \lim_{x \to \infty} \frac{1}{x} = 0
  ```



### Summations
Summations are supported with the following syntax:

  ```latex
  \sum_{[INDEX] = [START-VALUE]}^{[END-VALUE]} [EXPRESSION]
  ```

  - Example:
  **Input-selection:**
  ```latex
  \sum_{n = 1}^{\infty} \frac{1}{n^2}
  ```

  **After execution:**
  ```latex
  \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}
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