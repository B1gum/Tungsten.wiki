# Evaluate Functionality

## Overview
The **Evaluate** functionality of Tungsten is implemented by two seperate commands, namely `:TungstenAutoEval` and `:TungstenAutoEvalNumeric`, which allow the user to evaluate LaTeX-formatted equations either symbolically or numerically. Both of the commands works by the user visually selecting an expression written in standard LaTeX-syntax in NeoVim and then running the command whereafter Tungsten will automatically append an =-sign and the result.

  - Example:

  **Input-selection:**
  ```latex
  2 \cdot 2
  ```

  **After execution:**
  ```latex
  2 \cdot 2 = 4
  ```

## Extend of functionality and expected syntax
Currently the plugin supports evaluation of:
  - Simple Arithmetic Expressions, 
  - Ordinary Derivatives,
  - Partial Derivatives,
  - Integrals
  - Limits,
  - Summations,


### Simple Arithmetic Expressions
Currently it is possible to evaluate expressions containing any of the following latex commands
  - `\sin`
  - `\cos`
  - `\tan`
  - `\exp`
  - `\ln` (log base e)
  - `\log` (log base 10)
  - `\pi`
  - `\sqrt`
  - `\cdot`
