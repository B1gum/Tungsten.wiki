# Plotting Functionality

## Overview
The **Plotting** functionality of Tungsten allows users to generate graphical representations of mathematical expressions directly within Neovim. By leveraging WolframScript, Tungsten processes LaTeX-formatted functions and produces plots in various formats, enhancing visualization and analysis within your writing environment.

## Commands

### `:TungstenPlot`
  - **Purpose:**

    Generates a **graphical plot** of a single LaTeX-formatted mathematical function.


  - **Usage:**

    1. **Select the Function**
      - Enter visual mode by pressing `v` or `V`.
      - Highlight the LaTeX-formatted function you wish to plot.

    2. **Execute the Command:**
      - Run `:TungstenPlot`.

  - **Example:**

    **Input Selection:**
    ```latex
    \sin(x)
    ````

    **After Execution:**
      - A plot of `sin(x)` is generated and saves as `plot_<timestamp>.pdf` in your current working directory.
      - The buffer is updated with a reference to the generated plot file.

## Expected Syntax

  - **LaTeX-Formatted Expressions:**

    The selected text should consist of valid LaTeX-formatted mathematical expressions. 

  - **Plot Customization:**

    You may include parameters such as a plot-range enclosed within `[]` and/or a style-specification enclosed within `{}`.
    - **Range Customization**

      For customization of the plotting range enclose the desired range within `[]`, such as `[XMIN, XMAX; YMIN, YMAX]`. For 2D-plots a maximum of 2 ranges can be given (an x-range and a y-range) although giving only 1 (x-range) or none of the ranges is also valid syntax. If no range is given the expression is plotted from -10 to 10 in the x-direction and the plot-command will automatically scale the y-axis. For 3D-plots a maximum of three ranges can be given (x-range, y-range and z-range) like `[XMIN, XMAX; YMIN, YMAX; ZMIN, ZMAX]`. Also giving only 2 ranges (x- and y-range) or none is also supported. If none are chosen the expression is plotted from -10 to 10 along both the x- and y-axises.

    - **Style Customization**

      For customization of the plot-style a couple of different options are available. All should be enclosed within `{}` and seperated by `,`. A legend can be added by `{legend}`. Line-colours can be added by writing out the color inside the `{}` like `{red}` or `{blue}`. 
      The line-colours will be assigned to the different plots in the order they are given. So
      ```latex
      \sin(x), \cos(x) {red, blue}
      ```
      Would plot the functions `sin(x)` in red and `cos(x)` in blue. 
      The line-widths can be modified by writing a number whitin the `{}`. Such as `{10}`, which would give the plot a line-width of "10". 
      The linestyle can also be either solid (`{-}`) or dashed (`{--}`), written either like `{red--}` if a dashed red line is wanted and like `{--}` if a dashed line in a default-colour is desired.

## Usage Examples

### Plotting a Single function in 2D

  1. **Select Function:**

    ```latex
    \cos(x)
    ```

  2. **Run Command:**
    
    ```vim
    :TungstenPlot
    ```

  3. **Result:**

    - A plot of `cos(x)` is generated and saved as `plot_<timestamp>.pdf`.
    - The buffer is updated with

      ```latex
      \cos(x)
      \includegraphics[width=0.5\textwidth]{plot_<timestamp>.pdf}
      ```

### Plotting multiple functions in 2D

  1. **Select Functions Seperated by Comma:**

    ```latex
    \cos(x), \sin(x)
    ```

  2. **Run Command:**
    
    ```vim
    :TungstenPlot
    ```

  3. **Result:**

    - A plot of `cos(x)` and `sin(x)` is generated and saved as `plot_<timestamp>.pdf`.
    - The buffer is updated with

      ```latex
      \cos(x), \sin(x)
      \includegraphics[width=0.5\textwidth]{plot_<timestamp>.pdf}
      ```


### Plotting a Single function in 2D, with a specified range and customization

  1. **Select Function with Range Specifiation and Customization Options:**

    ```latex
    \cos(x) [-Pi, Pi] {legend, red--}
    ```

  2. **Run Command:**
    
    ```vim
    :TungstenPlot
    ```

  3. **Result:**

    - A plot of `cos(x)` drawn in a dashed red line from `-Pi` to `Pi` is generated with a legend and saved as `plot_<timestamp>.pdf`.
    - The buffer is updated with

      ```latex
      \cos(x) [-Pi, Pi] {legend, red--}
      \includegraphics[width=0.5\textwidth]{plot_<timestamp>.pdf}
      ```

### Plotting multiple function in 2D, with a specified range and customization

  1. **Select Function with Range Specifiation and Customization Options:**

    ```latex
    \cos(x), \sin(x) [-Pi, Pi; -2, 2] {legend, red--, 10, -, 5}
    ```

  2. **Run Command:**
    
    ```vim
    :TungstenPlot
    ```

  3. **Result:**

    - A plot with a y-axis of -2 to 2 of `cos(x)` drawn in a dashed red line with a thickness of "10" and `sin(x)` drawn in a solid line with a default color and a thickness of "5" from `-Pi` to `Pi` is generated with a legend and saved as `plot_<timestamp>.pdf`.
    - The buffer is updated with

      ```latex
      \cos(x), \sin(x) [-Pi, Pi; -2, 2] {legend, red--, 10, -, 5}
      \includegraphics[width=0.5\textwidth]{plot_<timestamp>.pdf}
      ```

### Plotting a Single function in 3D with a Specified Range

  1. **Select Function:**

    ```latex
    \cos(x \cdot y) [-Pi, Pi; -Pi, Pi; -2, 2]
    ```

  2. **Run Command:**
    
    ```vim
    :TungstenPlot
    ```

  3. **Result:**

    - A plot with an x-range of -pi to pi, a y-range of -pi to pi and a z-range of -2 to 2 of `cos(x * y)` is generated and saved as `plot_<timestamp>.pdf`.
    - The buffer is updated with

      ```latex
      \cos(x \cdot y) [-Pi, Pi; -Pi, Pi; -2, 2]
      \includegraphics[width=0.5\textwidth]{plot_<timestamp>.pdf}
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

  - **Asynchronous Plotting Failures:**

    - **Issue:**
      Plotting commands do not return results or display error messages

    - **Solution:**
      - Enable debug mode by setting `DEBUG = true` in ùtils.lua`to view detailed logs.
      - Check Neovim's message area for error outputs

## Additional Information
  - **Customization:**
    - You can customize preprocessing rules by modifying the `preprocess_equation` function in `utils.lua`.
    - We are working on making an integrated feature to allow for easier customization of syntax. 

  - **Plot Formats:**
    - By default, plots are saved in PDF format. You can modify the output format by adjusting the WolframScript commands in the `async.lua` file if needed.

  - **Contribution:**
    - For enhancements or bug reports, please visit the [Tungsten GitHub Repository](https://github.com/B1gum/Tungsten).
