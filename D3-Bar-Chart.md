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

This function is the starting point of a chain of D3 methods that form a graph in a svg element.


## Set attributes to make the chart better readable
```javascript
    const margin = { top: 100, right: 40, bottom: 40, left: 100 };
    const innerWidth = width - margin.left - margin.right;
    const innerHeight = height - margin.top - margin.bottom;
```
These variables and their values are for presentation purposes. The values are used to compute scales and bars in the graph. The margins are used to create some margins within the SVG.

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

Here we define the scales that are used to place our data.

## Create group to work with
```javascript
   const g = svg
      .append("g")
      .attr("transform", `translate(${margin.left},${margin.top})`);
```
We create a data group called 'g'. With this group we can manipulate and draw datapoints.

## Create axis and ticks to make graph readable
```javascript
    g.append("g")
      .classed("y-axis", true)
      .call(d3.axisLeft(yScale));

    g.append("g")
      .classed("x-axis", true)
      .call(d3.axisBottom(xScale))
      .attr("transform", `translate(0,${innerHeight})`);
```


## Add titles to graph and axis
```javascript
  // Set title to graph
    g.append("text")
      .attr("x", width / 3)
      .attr("y", 0 - margin.top / 4)
      .attr("text-anchor", "middle")
      .classed("graphTitle", true)
      .text("Aantal foto's per jaartal");

    // Set title to Y-axis
    g.append("text")
      .attr("y", -50)
      .attr("x", -width / 2)
      .attr("text-anchor", "middle")
      .classed("yTitle", true)
      .text("Jaartal")
      .attr("transform", function(d) {
        return "rotate(-90)";
      });

    // Set title to X-Axis
    g.append("text")
      .attr("x", width / 3)
      .attr("y", innerHeight * 1.023)
      .attr("text-anchor", "middle")
      .classed("xTitle", true)
      .text("Aantal Foto's");
```
Append text elements to selected graphs. Add text and position them.

## Draw the bars!
```javascript
   g.selectAll("rectangle")
      .data(nestedData)
      .enter()
      .append("rect")
      .attr("class", "rectangle")
      .attr("y", d => yScale(yValue(d)))
      .attr("width", d => xScale(xValue(d)))
      .attr("height", yScale.bandwidth())
```

The actual bars that represent the data are being drawn here.

## Retrieve imagelinks based on selection and pass them to DOM
```javascript
      // retrieve image links
      .on("click", function(d) {
        const selectedYearCollection = [];
        gallery.forEach(element => {
          if (element.date == d.key) {
            selectedYearCollection.push(element.imgLink.value);
          }
          d3.select("#selectionHead")
          .text("De foto's uit het jaar: " + d.key);
          d3.select("ul").remove(); // Delete gallery section
        });


              const ul = d3
          .select("#selectionSection")
          .append("ul")
          .attr("class", "selectionList")
          .data(selectedYearCollection);

        ul.selectAll("li")
          .data(selectedYearCollection)
          .enter()
          .append("li")
          .append("a")
          .attr("href", String)
          .append("img")
          .attr("src", String)
          .html(String);
```

Create or remove a previous list full of retrieved images. This sections presents the images on click so you don't need to present them at first. Saves loading time!

## Create Tooltip
```javascript
      // Tooltip  (source: https://bl.ocks.org/alandunning/274bf248fd0f362d64674920e85c1eb7)
      .on("mousemove", function(d) {
        tooltip
          .style("left", d3.event.pageX - 50 + "px")
          .style("top", d3.event.pageY - 70 + "px")
          .style("display", "inline-block")
          .html("Jaartal: " + d.key + "<br>" + "Aantal foto: " + d.value.count);
      })
      .on("mouseout", function(d) {
        tooltip.style("display", "none");
      });
```

A handy tooltip to instruct the user what to do and to read data easier.

## Selecting specific data (enter update exit)
```javascript
    d3
      .select("form")
      .style("left", "16px")
      .style("top", "16px")
      .append("select")
      .on("change", function() {
        let selectedYear = this.value;
        let filterData = nestedData.filter(function(d) {
          return d.key == selectedYear;
        });

        d3.select("svg#chart1")
          .selectAll("rect")
          .data(filterData)
          .exit()
          .remove();
```

We select data out of the dataset based on the selection the user makes in the form. The property is being used to retrieve the right data out of the filterData set. This data is being parsed to all the rectangle that are needed (1) and the rest of the rectangles are not needed anymore, thus being remove with the .exit() and .remove() methods.

## Render the whole thing again with selected data
```javascript

        //setup scales
        const xValue = d => d.value.count;
        const yValue = d => d.key;
        const margin = { top: 40, right: 40, bottom: 40, left: 100 };
        const innerWidth = 500 - margin.left - margin.right;
        const innerHeight = 300 - margin.top - margin.bottom;
        const xScale = d3
          .scaleLinear()
          .domain([0, d3.max(nestedData, xValue)])
          .range([0, innerWidth]);

        const yScale = d3   // set y-Scale
          .scaleBand()      // Adjust to size based on data
          .domain(filterData.map(yValue))
          .range([0, innerHeight])
          .padding(0.05);

        const g = svg    // Create SVG as group
          .select("g")
          .attr("transform", `translate(${margin.left},${margin.top})`);

        d3.select(".y-axis").call(d3.axisLeft(yScale)); // //Set Axis and ticks to y axis

        d3.select(".x-axis")      // Set Axis and ticks to x-axis
          .call(d3.axisBottom(xScale))
          .attr("transform", `translate(0,${innerHeight})`);

        g.select(".graphTitle") // Set title to graph
          .attr("x", innerWidth / 2)
          .attr("text-anchor", "middle")
          .text("Aantal foto's in de periode: " + filterData[0].key);

        g.select(".yTitle") // Set title to Y-axis
          .attr("y", -50)
          .attr("x", -innerWidth / 3)
          .attr("text-anchor", "middle")
          .text("Jaartal")
          .attr("transform", function(d) {
            return "rotate(-90)";
          });

        g.select(".xTitle") // Set title to X-Axis
          .attr("x", innerWidth / 3)
          .attr("y", innerHeight + 50)
          .attr("text-anchor", "middle")
          .text("Aantal Foto's");

        g.selectAll("rectangle")
          .data(filterData)
          .enter()
          .select("rect")
          .attr("class", "rectangle")
          .attr("y", d => yScale(yValue(d)))
          .attr("width", d => xScale(xValue(d)))
          .attr("height", yScale.bandwidth());

        
      })
      .selectAll("option")
      .data(nestedData)
      .enter()
      .append("option")
      .attr("value", d => d.key)
      .text(d => d.key);
```

Some sloppy coding. But what happens here is that the chart is being drawn with the new values, scales are being adjusted. And the titles aswel.

I should've written this in reusable functions but I did not have overhead anymore of my own project anymore.








