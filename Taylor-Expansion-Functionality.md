# Taylor Expansion Functionality

## Overview

The **Taylor Expansion Functionality** of Tungsten enables users to compute Taylor series expansions of LaTeX-formatted mathematical expressions directly within Neovim. By leveraging WolframScript, Tungsten processes complex functions and returns their Taylor series expansions, facilitating a seamless analytical experience within your coding environment.

## Commands

### `:TungstenTaylor`

  - **Purpose:**
    Performs a **symbolic Taylor series expansion** of the selected LaTeX-formatted mathematical expression around a specified point up to a given order.

  - **Usage:**

    1. **Select the Expression:**

      - Enter Visual mode by pressing `v` or `V`.
      - Highlight the LaTeX-formatted function you wish to expand.

    2. **Execute the Command:**

      - Run `:RungstenTaylor`

  - **Example:**

    **Input Selection:**

    ```latex
    e^{x} [x, 0, 3]
    ```

    **After Execution:**

    ```latex
    e^{x} \approx 1 + x + \frac{x^2}{2} + \frac{x^3}{6}

## Expected Syntax

  - **LaTeX-Formattex Expressions:**
    The selected text should be a valid LaTeX-formatted mathematical expression representing the function you wish to expand. Tungsten preprocesses these expressions to convert them into a format compatible with WolframScript for Taylor series computation.

  - **Supported Features:**

    - **Polynomial and Exponential Functions:**

      ```latex
      e^{x}, \ln(x), \sin(x), \cos(x)
      ```

    - **Rational Functions:**

      ```latex
      \frac{1}{1-x}, \frac{x^2 + 3x + 2}{x + 1}
      ```

    - **Trigonometric Functions:**

      ```latex
      \sin(x), \cos(x), \tan(x)
      ```

    - **Composite Functions:**

      ```latex
      \ln(\sin(x)), e^{\cos(x)}
      ```

  - **Additional Parameters**

    - **Variable of expansion:** Specify the variable about which you want to expand.
    - **Expansion Point:** Specify the point around which to expand (default is usually 0).
    - **Order:** Define the order to which power the series should be computed.


## Usage Examples

### Taylor Series Expansion around 0 to order 3

  1. **Select Expression:**
    ```latex
    \sin(x) [x, 0, 3]
    ```

  2. **Run Command:**
    ```vim
    :TungstenTaylor
    ````

  3. **Result:**
    ```latex
    \sin(x) [x, 0, 3] \approx x - \frac{x^3}{6}
    ```

### Taylor Series Expansion around 1 to order 5

  1. **Select Expression:**
    ```latex
    e^{x} [x, 1, 5]
    ```

  2. **Run Command:**
    ```vim
    :TungstenTaylor
    ````

  3. **Result:**
    ```latex
    e^{x} [x, 1, 5] \approx e + e(x-1) + \frac{e}{2}(x-1)^2 + \frac{e}{6}(x-1)^3 + \frac{e}{24}(x-1)^4 + \frac{e}{120}(x-1)^5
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