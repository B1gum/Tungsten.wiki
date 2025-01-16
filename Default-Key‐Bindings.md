# Default Key-Bindings

## Overview

The **Tungsten** plugin offers a set of default key-bindings designed to streamline the process of evaluating, simplifying, solving equations, expanding Taylor series, and plotting mathematical expressions within Neovim. These key-bindings provide quick access to Tungsten's functionalities, enhancing your productivity and workflow efficiency.

## Default Key-Bindings

Below is a list of the default key-bindings provided by Tungsten. Each binding is associated with a specific command and functionality.

| **Key Combination** | **Command**                    | **Functionality**                              |
|---------------------|--------------------------------|------------------------------------------------|
| `<leader>tea`       | `:TungstenAutoEval`.           | Evaluate expression                            |
| `<leader>ten`       | `:TungstenAutoEvalNumeric`     | Evaluate expression numerically                |
| `<leader>ten`       | `:TungstenAutoSimplify`        | Simplify expression symbolically               |
| `<leader>teS`       | `:TungstenAutoSimplifyNumeric` | Simplify expression numerically                |
| `<leader>tm`        | `open_tungsten_picker`         | Opens the tungsten-telescope command picker    |
| `<leader>ts0`       | `:TungstenSolve`               | Solve expression for variable                  |
| `<leader>tss`       | `:TungstenSolveSystem`         | Solve system of equations                      |
| `<leader>tt`        | `:TungstenTaylor`              | Generate Taylor-expansion                      |
| `<leader>tp`        | `:TungstenPlot`                | Plot an expression                             |
> **Note:**  
> - `<Leader>` is a placeholder for your leader key in Neovim, which is typically set to `\` by default. You can customize it to any key of your preference.
