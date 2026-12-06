# JavaScript

Each view is a [Reusable Chart](https://bost.ocks.org/mike/chart/) (a closure with getter-setter methods). `index.html` loads the files in this order:

* `constants.js`: shared groups, palette, default thresholds, slope rule, formatters, notable-country rule and 3-survey flag (the `SDG` object).
* `scatterplot.js`: V1, the quadrant scatterplot with brushing, keyboard selection and notable-country labels.
* `map.js`: V2, the choropleth world map with zoom buttons, markers and 3-survey hatching.
* `trajectoryPanel.js`: V3, survey points and trend lines for the selected countries.
* `legend.js`: V4, the clickable legend with live group counts.
* `visualization.js`: loads the data, builds the views and links them through one `d3.dispatch`, and wires up the sliders, region filters, Reset, the shared tooltip and the "Where does your country fit?" panel.
