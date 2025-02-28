<h1>DataLineAngle Class - API Documentation</h1>

<p>The <code>DataLineAngle</code> class is designed to analyze angular distributions in scientific datasets. It extends the <code>DataLine</code> class and includes specialized methods for computing orientation order parameters, fitting angular distributions, and generating visualizations such as polar plots and graininess maps.</p>

<h2>Table of Contents</h2>
<ul>
<li><a href="#init">__init__</a></li>
<li><a href="#orientation_order_parameter">orientation_order_parameter</a></li>
<li><a href="#dchis">dchis</a></li>
<li><a href="#renormalize_symmetry">renormalize_symmetry</a></li>
<li><a href="#fit_eta">fit_eta</a></li>
<li><a href="#model">model</a></li>
<li><a href="#func2minimize">func2minimize</a></li>
<li><a href="#plot_polar">plot_polar</a></li>
<li><a href="#_plot_polar">_plot_polar</a></li>
<li><a href="#_plot_extra_polar">_plot_extra_polar</a></li>
<li><a href="#plot_graininess">plot_graininess</a></li>
<li><a href="#_plot_graininess">_plot_graininess</a></li>
<li><a href="#_plot_graininess_ax2">_plot_graininess_ax2</a></li>
<li><a href="#_plot_graininess_ax3">_plot_graininess_ax3</a></li>
<li><a href="#_plot_graininess_main">_plot_graininess_main</a></li>
<li><a href="#_plot_graininess_extra">_plot_graininess_extra</a></li>
</ul>

<h2>Methods</h2>

<h3 id="init"><code>__init__(self, infile=None, x=None, y=None, name=None, plot_args=None, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Initializes a <code>DataLineAngle</code> object, inheriting from the base <code>DataLine</code> class.</p>

<strong>Parameters:</strong>
<ul>
<li><code>infile</code> (<em>str, optional</em>): Path to the data file.</li>
<li><code>x</code> (<em>array-like, optional</em>): Angular values (e.g., degrees or radians).</li>
<li><code>y</code> (<em>array-like, optional</em>): Intensity or signal values.</li>
<li><code>name</code> (<em>str, optional</em>): Name identifier for the dataset.</li>
<li><code>plot_args</code> (<em>dict, optional</em>): Matplotlib-style plotting arguments.</li>
<li><code>kwargs</code>: Additional metadata.</li>
</ul>

<strong>Usage Example:</strong>
```python
data = DataLineAngle(x=[0, 30, 60, 90], y=[10, 20, 15, 5], name="Angular Data")
```

<h3 id="orientation_order_parameter"><code>orientation_order_parameter(self, n=2)</code></h3>
<p><strong>Description:</strong><br>
Calculates the orientation order parameter based on the angular dataset.</p>

<strong>Parameters:</strong>
<ul>
<li><code>n</code> (<em>int, default=2</em>): The order of the symmetry function.</li>
</ul>

<strong>Returns:</strong>
<p><code>float</code>: Computed order parameter.</p>

<strong>Usage Example:</strong>
```python
order_param = data.orientation_order_parameter(n=4)
```

<h3 id="dchis"><code>dchis(self)</code></h3>
<p><strong>Description:</strong><br>
Computes the differential change in chi (angular values) in the dataset.</p>

<strong>Returns:</strong>
<p><code>array-like</code>: Array of differential chi values.</p>

<strong>Usage Example:</strong>
```python
differential_chi = data.dchis()
```

<h3 id="renormalize_symmetry"><code>renormalize_symmetry(self, n=2)</code></h3>
<p><strong>Description:</strong><br>
Renormalizes the dataset according to a given symmetry order.</p>

<strong>Parameters:</strong>
<ul>
<li><code>n</code> (<em>int, default=2</em>): The order of symmetry used for normalization.</li>
</ul>

<strong>Returns:</strong>
<p>None (modifies the dataset in place).</p>

<strong>Usage Example:</strong>
```python
data.renormalize_symmetry(n=4)
```

<h3 id="fit_eta"><code>fit_eta(self)</code></h3>
<p><strong>Description:</strong><br>
Fits the angular distribution to extract an order parameter <code>eta</code>.</p>

<strong>Returns:</strong>
<p><code>dict</code>: Dictionary containing the fit parameters.</p>

<strong>Usage Example:</strong>
```python
fit_results = data.fit_eta()
```

<h3 id="model"><code>model(self, x, eta, A, B)</code></h3>
<p><strong>Description:</strong><br>
Defines a mathematical model for fitting the angular distribution data.</p>

<strong>Parameters:</strong>
<ul>
<li><code>x</code> (<em>array-like</em>): Angular values.</li>
<li><code>eta</code> (<em>float</em>): Order parameter for the model.</li>
<li><code>A</code> (<em>float</em>): Scaling factor.</li>
<li><code>B</code> (<em>float</em>): Background intensity.</li>
</ul>

<strong>Returns:</strong>
<p><code>array-like</code>: Modeled values based on the input parameters.</p>

<strong>Usage Example:</strong>
```python
modeled_values = data.model(x=data.x, eta=0.5, A=10, B=1)
```

<h3 id="func2minimize"><code>func2minimize(self, params, x, y)</code></h3>
<p><strong>Description:</strong><br>
Defines the function to be minimized when fitting the angular distribution model.</p>

<strong>Parameters:</strong>
<ul>
<li><code>params</code> (<em>dict</em>): Dictionary of fit parameters.</li>
<li><code>x</code> (<em>array-like</em>): Angular values.</li>
<li><code>y</code> (<em>array-like</em>): Observed data values.</li>
</ul>

<strong>Returns:</strong>
<p><code>array-like</code>: Residuals between observed data and model predictions.</p>

<strong>Usage Example:</strong>
```python
residuals = data.func2minimize(params={'eta': 0.5, 'A': 10, 'B': 1}, x=data.x, y=data.y)
```

<h3 id="plot_polar"><code>plot_polar(self, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Generates a polar plot representation of the angular data.</p>

<strong>Parameters:</strong>
<ul>
<li><code>kwargs</code>: Additional plotting arguments for customization.</li>
</ul>

<strong>Returns:</strong>
<p>None (displays the polar plot).</p>

<strong>Usage Example:</strong>
```python
data.plot_polar()
```

<h3 id="_plot_polar"><code>_plot_polar(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method for plotting angular data on a provided Matplotlib polar axis.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional arguments for customization.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
data._plot_polar(ax)
plt.show()
```

<h3 id="_plot_extra_polar"><code>_plot_extra_polar(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method for adding extra elements to the polar plot.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional arguments for customization.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_extra_polar(ax)
```

<h3 id="plot_graininess"><code>plot_graininess(self, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Generates a plot to visualize the graininess or texture of the angular data distribution.</p>

<strong>Parameters:</strong>
<ul>
<li><code>kwargs</code>: Additional plotting arguments.</li>
</ul>

<strong>Returns:</strong>
<p>None (displays the graininess plot).</p>

<strong>Usage Example:</strong>
```python
data.plot_graininess()
```

<h3 id="_plot_graininess"><code>_plot_graininess(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method for plotting graininess on a given Matplotlib axis.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional customization options.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots()
data._plot_graininess(ax)
plt.show()
```

<h3 id="_plot_graininess_ax2"><code>_plot_graininess_ax2(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method to add secondary axis visualization for graininess analysis.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional customization options.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_graininess_ax2(ax)
```

<h3 id="_plot_graininess_ax3"><code>_plot_graininess_ax3(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method for adding tertiary axis visualization to the graininess analysis.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional customization options.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_graininess_ax3(ax)
```

<h3 id="_plot_graininess_main"><code>_plot_graininess_main(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Core function to plot the primary visualization of graininess.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional customization options.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_graininess_main(ax)
```


<h3 id="_plot_graininess_extra"><code>_plot_graininess_extra(self, ax, **kwargs)</code></h3>
<p><strong>Description:</strong><br>
Internal method to add extra elements to the graininess plot.</p>

<strong>Parameters:</strong>
<ul>
<li><code>ax</code> (<em>matplotlib.axes.Axes</em>): Matplotlib axis to plot on.</li>
<li><code>kwargs</code>: Additional customization options.</li>
</ul>

<strong>Returns:</strong>
<p>None.</p>

<strong>Usage Example:</strong>
```python
data._plot_graininess_extra(ax)
```

<h2>Summary Table</h2>
<table>
<tr><th>Function</th><th>Description</th></tr>
<tr><td><code>__init__</code></td><td>Initializes the DataLineAngle object.</td></tr>
<tr><td><code>orientation_order_parameter</code></td><td>Computes orientation order parameter.</td></tr>
<tr><td><code>dchis</code></td><td>Calculates differential change in chi values.</td></tr>
<tr><td><code>renormalize_symmetry</code></td><td>Renormalizes dataset using symmetry constraints.</td></tr>
<tr><td><code>fit_eta</code></td><td>Fits angular distribution to extract order parameter.</td></tr>
<tr><td><code>model</code></td><td>Defines a mathematical model for angular data fitting.</td></tr>
<tr><td><code>func2minimize</code></td><td>Defines function for optimization-based fitting.</td></tr>
<tr><td><code>plot_polar</code></td><td>Creates a polar plot visualization.</td></tr>
<tr><td><code>_plot_polar</code></td><td>Internal function for plotting polar data.</td></tr>
<tr><td><code>_plot_extra_polar</code></td><td>Adds extra elements to polar plots.</td></tr>
<tr><td><code>plot_graininess</code></td><td>Plots the graininess of angular distribution.</td></tr>
<tr><td><code>_plot_graininess</code></td><td>Internal function for graininess plotting.</td></tr>
<tr><td><code>_plot_graininess_ax2</code></td><td>Additional graininess analysis on secondary axis.</td></tr>
<tr><td><code>_plot_graininess_ax3</code></td><td>Additional graininess analysis on tertiary axis.</td></tr>
<tr><td><code>_plot_graininess_main</code></td><td>Core function for primary graininess plotting.</td></tr>
<tr><td><code>_plot_graininess_extra</code></td><td>Adds extra elements to the graininess plot.</td></tr>
</table>



