# How to make a bar chart with D3
In this section I explain how I made my barchart with D3.

## Create an HTML SVG element
We need a place in our HTML file to start drawing the charts.
We create an svg element with the attribute: `id = chart1` 

## Create variable to work with with d3.select
```javascript
const svg = d3.select("svg#chart1");
```

## Create settings for chart
Then we set the height and width to work with:

```javascript
const width = window.innerWidth;
const height = nestedData.length * 40;
```

## Create X and Y values to work with
We start by creating the render function:

```javascript
 const render = data => {
    const xValue = d => d.value.count;
    const yValue = d => d.key;
```

## Create tooltip element
We will be using a tooltip that works on a hover action.
```javascript
const tooltip = d3
      .select("body")
      .append("div")
      .attr("class", "toolTip");
```

## Set more attributes to make the chart better readable
```javascript
    const margin = { top: 100, right: 40, bottom: 40, left: 100 };
    const innerWidth = width - margin.left - margin.right;
    const innerHeight = height - margin.top - margin.bottom;
```

## Initiate X and Y axis
```javascript
    const xScale = d3
      .scaleLinear()
      .domain([0, d3.max(data, xValue)])
      .range([0, innerWidth]);

    const yScale = d3
      .scaleBand()
      .domain(data.map(yValue))
      .range([0, innerHeight])
      .padding(0.05);
```



