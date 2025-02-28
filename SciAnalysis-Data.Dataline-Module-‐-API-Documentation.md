<h1>DataLine Class - API Documentation</h1>

<p>The <code>DataLine</code> class is designed to handle one-dimensional scientific data, such as line cuts from scattering images. This class provides a variety of methods for data manipulation, analysis, and visualization. Users can load data from files, apply transformations, perform statistical analysis, and generate plots using built-in tools.</p>

<h2>Table of Contents</h2>
<ul>
<li><a href="#init">__init__</a></li>
<li><a href="#load">load</a></li>
<li><a href="#load_custom">load_custom</a></li>
<li><a href="#copy_labels">copy_labels</a></li>
<li><a href="#save_data">save_data</a></li>
<li><a href="#get_x_spacing">get_x_spacing</a></li>
<li><a href="#sub_range">sub_range</a></li>
<li><a href="#target_x">target_x</a></li>
<li><a href="#target_y">target_y</a></li>
<li><a href="#target_y_max">target_y_max</a></li>
<li><a href="#sort_x">sort_x</a></li>
<li><a href="#sort_y">sort_y</a></li>
<li><a href="#trim">trim</a></li>
<li><a href="#kill_x">kill_x</a></li>
<li><a href="#remove_spurious">remove_spurious</a></li>
<li><a href="#smooth">smooth</a></li>
<li><a href="#stats">stats</a></li>
<li><a href="#plot">plot</a></li>
<li><a href="#_plot">_plot</a></li>
<li><a href="#_plot_main">_plot_main</a></li>
<li><a href="#_plot_extra">_plot_extra</a></li>
<li><a href="#process_plot_args">process_plot_args</a></li>
<li><a href="#_plot_interact">_plot_interact</a></li>
<li><a href="#_scroll_event">_scroll_event</a></li>
<li><a href="#copy">copy</a></li>
</ul>



<h2><code>DataLine</code> Class</h2>
<p>Represents <strong>1D data</strong> (e.g., line cuts from scattering images). Provides methods to <strong>load, process, and visualize</strong> 1D data.</p>

<h3 id="init"><code>__init__(self, infile=None, x=None, y=None, name=None, plot_args=None, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Initializes a <code>DataLine</code> object from a file or given <code>x</code> and <code>y</code> arrays.</p>

<strong>Parameters:</strong>
<ul>
<li><code>infile</code> (<em>str, optional</em>): Path to the data file.</li>
<li><code>x</code> (<em>array-like, optional</em>): X-axis values.</li>
<li><code>y</code> (<em>array-like, optional</em>): Y-axis values.</li>
<li><code>name</code> (<em>str, optional</em>): Identifier for the dataset.</li>
<li><code>plot_args</code> (<em>dict, optional</em>): Matplotlib-style plotting arguments.</li>
<li><code>kwargs</code>: Additional metadata.</li>
</ul>

<strong>Usage Example:</strong>
```python
data = DataLine(x=[1, 2, 3], y=[10, 20, 30], name="Sample Data")
```

<h3 id="load"><code>load(self, infile, format='auto', **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Loads data from a file into the <code>DataLine</code> object.</p>

<strong>Parameters:</strong>
<ul>
<li><code>infile</code> (<em>str</em>): File path.</li>
<li><code>format</code> (<em>str, default='auto'</em>): File format.</li>
<li><code>kwargs</code>: Additional options.</li>
</ul>

<strong>Returns:</strong>
<p>None (modifies <code>self.x</code> and <code>self.y</code> in place).</p>

<strong>Usage Example:</strong>
```python
data = DataLine()
data.load('example_data.txt', format='custom')
```

<h3 id="load_custom"><code>load_custom(self, infile, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Loads data from a custom-formatted file.</p>

<strong>Parameters:</strong>
<ul>
<li><code>infile</code> (<em>str</em>): File path.</li>
<li><code>kwargs</code>: Additional options.</li>
</ul>

<strong>Usage Example:</strong>
```python
data.load_custom('custom_data.txt')
```

<h3 id="copy_labels"><code>copy_labels(self, source)</code></h3>
<p><strong>Description:</strong><br>
Copies metadata labels from another <code>DataLine</code> object.</p>

<strong>Usage Example:</strong>
```python
data.copy_labels(source_data)
```

<h3 id="save_data"><code>save_data(self, filename)</code></h3>
<p><strong>Description:</strong><br>
Saves the data to a file.</p>

<strong>Parameters:</strong>
<ul>
<li><code>filename</code> (<em>str</em>): Path to output file.</li>
</ul>

<strong>Usage Example:</strong>
```python
data.save_data('output.dat')
```

<h3 id="get_x_spacing"><code>get_x_spacing(self)</code></h3>
<p><strong>Description:</strong><br>
Calculates the average spacing between consecutive X values in the dataset.</p>

<strong>Returns:</strong>
<p><code>float</code>: The average spacing between X values.</p>

<strong>Usage Example:</strong>
```python
spacing = data.get_x_spacing()
```

<h3 id="sub_range"><code>sub_range(self, xmin, xmax)</code></h3>
<p><strong>Description:</strong><br>
Extracts a subset of the dataset where X values fall within a specified range.</p>

<strong>Parameters:</strong>
<ul>
<li><code>xmin</code> (<em>float</em>): Minimum X value for the subset.</li>
<li><code>xmax</code> (<em>float</em>): Maximum X value for the subset.</li>
</ul>

<strong>Returns:</strong>
<p>A new <code>DataLine</code> object containing only the specified range of data.</p>

<strong>Usage Example:</strong>
```python
subset = data.sub_range(0, 10)
```

<h3 id="target_x"><code>target_x(self, x_target)</code></h3>
<p><strong>Description:</strong><br>
Finds the closest available X value to the target X value in the dataset.</p>

<strong>Parameters:</strong>
<ul>
<li><code>x_target</code> (<em>float</em>): The target X value.</li>
</ul>

<strong>Returns:</strong>
<p><code>float</code>: The closest available X value in the dataset.</p>

<strong>Usage Example:</strong>
```python
closest_x = data.target_x(5.0)
```

<h3 id="target_y"><code>target_y(self, x_target)</code></h3>
<p><strong>Description:</strong><br>
Finds the Y value corresponding to the closest available X value in the dataset.</p>

<strong>Parameters:</strong>
<ul>
<li><code>x_target</code> (<em>float</em>): The target X value.</li>
</ul>

<strong>Returns:</strong>
<p><code>float</code>: The Y value corresponding to the closest available X value.</p>

<strong>Usage Example:</strong>
```python
y_value = data.target_y(5.0)
```

<h3 id="target_y_max"><code>target_y_max(self, xmin=None, xmax=None)</code></h3>
<p><strong>Description:</strong><br>
Finds the maximum Y value within an optional X range.</p>

<strong>Parameters:</strong>
<ul>
<li><code>xmin</code> (<em>float, optional</em>): Minimum X value for search.</li>
<li><code>xmax</code> (<em>float, optional</em>): Maximum X value for search.</li>
</ul>

<strong>Returns:</strong>
<p><code>float</code>: The maximum Y value found in the specified range.</p>

<strong>Usage Example:</strong>
```python
max_y = data.target_y_max(0, 10)
```

<h3 id="sort_x"><code>sort_x(self)</code></h3>
<p><strong>Description:</strong><br>
Sorts the dataset in ascending order based on the X values.</p>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.sort_x()
```

<h3 id="sort_y"><code>sort_y(self)</code></h3>
<p><strong>Description:</strong><br>
Sorts the dataset in ascending order based on the Y values.</p>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.sort_y()
```

<h3 id="trim"><code>trim(self, xmin=None, xmax=None)</code></h3>
<p><strong>Description:</strong><br>
Removes data points outside the given X range.</p>

<strong>Parameters:</strong>
<ul>
<li><code>xmin</code> (<em>float, optional</em>): Minimum X value.</li>
<li><code>xmax</code> (<em>float, optional</em>): Maximum X value.</li>
</ul>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.trim(xmin=0, xmax=10)
```

<h3 id="kill_x"><code>kill_x(self, x_value, tolerance=1e-6)</code></h3>
<p><strong>Description:</strong><br>
Removes all points with X values within the given tolerance of a specified value.</p>

<strong>Parameters:</strong>
<ul>
<li><code>x_value</code> (<em>float</em>): X value to remove.</li>
<li><code>tolerance</code> (<em>float, default=1e-6</em>): Tolerance range.</li>
</ul>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.kill_x(5.0)
```

<h3 id="remove_spurious"><code>remove_spurious(self, threshold)</code></h3>
<p><strong>Description:</strong><br>
Removes data points where Y values exceed a specified threshold.</p>

<strong>Parameters:</strong>
<ul>
<li><code>threshold</code> (<em>float</em>): Maximum allowable Y value.</li>
</ul>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.remove_spurious(threshold=100.0)
```

<h3 id="smooth"><code>smooth(self, sigma, bins=None)</code></h3>
<p><strong>Description:</strong><br>
Applies Gaussian smoothing to the dataset to reduce noise.</p>

<strong>Parameters:</strong>
<ul>
<li><code>sigma</code> (<em>float</em>): Width of Gaussian filter.</li>
<li><code>bins</code> (<em>int, optional</em>): Number of bins for smoothing.</li>
</ul>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.smooth(sigma=2.0)
```

<h3 id="stats"><code>stats(self)</code></h3>
<p><strong>Description:</strong><br>
Computes basic statistical properties of the dataset, such as mean, standard deviation, and range.</p>

<strong>Returns:</strong>
<p><code>dict</code>: Dictionary containing computed statistics.</p>

<strong>Usage Example:</strong>
```python
statistics = data.stats()
```

<h3 id="plot"><code>plot(self, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Generates a plot of the dataset using Matplotlib.</p>

<strong>Returns:</strong>
<p>None (displays the plot).</p>

<strong>Usage Example:</strong>
```python
data.plot()
```

<h3 id="_plot"><code>_plot(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method to plot data on a given Matplotlib axis.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional Matplotlib arguments.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots()
data._plot(ax)
plt.show()
```

<h3 id="_plot_main"><code>_plot_main(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method to plot the main data visualization.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional Matplotlib arguments.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_main(ax)
```

<h3 id="_plot_extra"><code>_plot_extra(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method to add additional elements to the data plot.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional Matplotlib arguments.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_extra(ax)
```

<h3 id="process_plot_args"><code>process_plot_args(self, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Processes and standardizes plot arguments for consistency across plotting methods.</p>

<strong>Parameters:</strong>
<ul>
<li><code>kwargs</code>: Dictionary of plotting arguments.</li>
</ul>

<strong>Returns:</strong>
<p><code>dict</code>: Processed plotting arguments.</p>

<strong>Usage Example:</strong>
```python
plot_args = data.process_plot_args(color='red')
```

<h3 id="_plot_interact"><code>_plot_interact(self, fig=None)</code></h3>
<p><strong>Description:</strong><br>
Creates an interactive Matplotlib plot.</p>

<strong>Parameters:</strong>
<ul>
<li><code>fig</code> (<em>matplotlib.figure.Figure, optional</em>): Matplotlib figure for interactive plotting.</li>
</ul>

<strong>Returns:</strong>
<p>None (displays interactive plot).</p>

<strong>Usage Example:</strong>
```python
data._plot_interact()
```

<h3 id="_scroll_event"><code>_scroll_event(self, event)</code></h3>
<p><strong>Description:</strong><br>
Handles scroll events in interactive plots.</p>

<strong>Parameters:</strong>
<ul>
<li><code>event</code> (<em>matplotlib.backend_bases.MouseEvent</em>): Matplotlib event object.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._scroll_event(event)
```

<h3 id="copy"><code>copy(self)</code></h3>
<p><strong>Description:</strong><br>
Creates a deep copy of the DataLine object.</p>

<strong>Returns:</strong>
<p><code>DataLine</code>: A new DataLine object with identical data.</p>

<strong>Usage Example:</strong>
```python
new_data = data.copy()
```

<h2>Summary Table</h2>
<table>
<tr><th>Function</th><th>Description</th></tr>
<tr><td><code>__init__</code></td><td>Initializes the DataLine object.</td></tr>
<tr><td><code>load</code></td><td>Loads data from a file.</td></tr>
<tr><td><code>load_custom</code></td><td>Loads data from a custom-formatted file.</td></tr>
<tr><td><code>copy_labels</code></td><td>Copies metadata labels from another DataLine object.</td></tr>
<tr><td><code>save_data</code></td><td>Saves the data to a file.</td></tr>
<tr><td><code>get_x_spacing</code></td><td>Calculates average X spacing.</td></tr>
<tr><td><code>sub_range</code></td><td>Extracts a subset of data.</td></tr>
<tr><td><code>target_x</code></td><td>Finds closest X value.</td></tr>
<tr><td><code>target_y</code></td><td>Finds corresponding Y value.</td></tr>
<tr><td><code>target_y_max</code></td><td>Finds maximum Y in a range.</td></tr>
<tr><td><code>sort_x</code></td><td>Sorts dataset by X values.</td></tr>
<tr><td><code>sort_y</code></td><td>Sorts dataset by Y values.</td></tr>
<tr><td><code>trim</code></td><td>Trims dataset by X range.</td></tr>
<tr><td><code>kill_x</code></td><td>Removes data points with specific X values.</td></tr>
<tr><td><code>remove_spurious</code></td><td>Removes Y values above threshold.</td></tr>
<tr><td><code>smooth</code></td><td>Applies Gaussian smoothing.</td></tr>
<tr><td><code>stats</code></td><td>Computes dataset statistics.</td></tr>
<tr><td><code>plot</code></td><td>Generates a standard plot.</td></tr>
<tr><td><code>_plot</code></td><td>Internal function for plotting.</td></tr>
<tr><td><code>_plot_main</code></td><td>Plots main visualization.</td></tr>
<tr><td><code>_plot_extra</code></td><td>Plots additional elements.</td></tr>
<tr><td><code>process_plot_args</code></td><td>Processes plot arguments.</td></tr>
<tr><td><code>_plot_interact</code></td><td>Creates interactive plots.</td></tr>
<tr><td><code>_scroll_event</code></td><td>Handles scroll events.</td></tr>
<tr><td><code>copy</code></td><td>Creates a deep copy of DataLine.</td></tr>
</table>



<hr>
<h2><strong>Disclaimer</strong></h2>
<p>This API documentation was generated using GPT-based analysis. While efforts have been made to ensure accuracy, please verify function behavior using the official SciAnalysis repository.</p></body></html><!--EndFragment-->
</body>
</html>



