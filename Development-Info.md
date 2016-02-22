# Project Dependences and technologies

Charts4SEDL uses the following technologies:
* Java as the general implementation language of all the logic.
* HTML5 + CSS3 + Javascript  as the main output for charts Rendering. Specifically, we currently suppor the generation of charts using [HighCharts](http://www.highcharts.com), and in the future we plan to provide support for using [plotly.js](https://plot.ly/javascript/)
* [Antlr](http://www.antlr.org) for charts specification parsing.
* [StringTemplate](http://www.stringtemplate.org) for generatiang the HTML+CSS+JavaScript of each chart.

# Architecture

Charts4SEDL uses the extension mechanisms provided by [the SEDL metamodel](https://github.com/isa-group/SEDL/wiki/SEDL-Meta-Model) to extend such language. This task is performed by the Parsing Subsystem. Additionally, it also uses the [extensibility mechanisms provided by the SEDLAnalyzer]() to compute the data and generate the charts (HTML5+CSS3+JavaScript) associated to each chart specification. This task is performed by the Rendering Subsystem.


# Important Classes



# Charts Specification Parsing

# Charts Rendering