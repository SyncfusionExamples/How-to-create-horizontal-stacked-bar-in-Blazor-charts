# How to Create a Horizontal Stacked Bar in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to create a horizontal stacked bar chart using Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts). The implementation uses multiple stacking bar series bound to a shared data source, allowing related values to be displayed as horizontally stacked segments within each category.

The chart renders country-based categorical data and compares multiple values within a single horizontal bar. By using stacked bar series, the sample helps visualize individual contributions to the overall total for each category while maintaining an easy-to-read horizontal layout.

## Features

- **Horizontal Stacked Bar visualization** - Demonstrates how to create horizontal stacked bar charts for comparing data across multiple categories.
- **Stacked series representation** - Displays multiple series within a single bar to show both individual contributions and cumulative totals.
- **Category-wise comparison** - Enables easy comparison of values across categories using a horizontal layout.
- **Contribution analysis** - Highlights the proportion contributed by each series within the overall category total.
- **Data binding support** - Binds multiple chart series to a data source and dynamically renders stacked bar segments.
- **Customizable Chart appearance** - Supports configuring colors, axes, titles, legends, data labels, and other visual elements.
- **Interactive data exploration** - Enhances user engagement with chart features such as tooltips, legends, and selection capabilities.
- **Improved readability for long labels** - Utilizes a horizontal orientation that is ideal for displaying categories with lengthy names.
- **Responsive Chart layout** - Adapts seamlessly across desktop, tablet, and mobile devices for a consistent viewing experience.
- **Syncfusion Chart integration** - Showcases the configuration and usage of the Syncfusion Blazor Chart component for rendering horizontal stacked bar charts.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`HorizontalBar.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `HorizontalBar.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

**Home.razor**:

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart>
    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@MedalDetails" XName="X" YName="YValue" Type="ChartSeriesType.StackingBar">
        </ChartSeries>
        <ChartSeries DataSource="@MedalDetails" XName="X" YName="YValue1" Type="ChartSeriesType.StackingBar">
        </ChartSeries>
    </ChartSeriesCollection>
</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double YValue { get; set; }
        public double YValue1 { get; set; }
    }

    public List<ChartData> MedalDetails = new List<ChartData>
    {
        new ChartData { X= "USA", YValue= 46, YValue1=56 },
        new ChartData { X= "GBR", YValue= 27, YValue1=17 },
        new ChartData { X= "CHN", YValue= 26, YValue1=36 },
        new ChartData { X= "UK", YValue= 56,  YValue1=16 },
        new ChartData { X= "AUS", YValue= 12, YValue1=46 },
        new ChartData { X= "IND", YValue= 26, YValue1=16 },
        new ChartData { X= "DEN", YValue= 26, YValue1=12 },
        new ChartData { X= "MEX", YValue= 34, YValue1=32 },
    };
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**

![Horizontal Stacked Bar](/Horizontal-stacked-bar.png)

[View the Sample in GitHub](https://github.com/SyncfusionExamples/How-to-create-horizontal-stacked-bar-in-Blazor-charts)

## Conclusion

We hope you enjoyed learning how to create stacked bar of Blazor Chart component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/pricing?category=ui-components) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/support/tickets/create), or [feedback portal](https://www.syncfusion.com/feedback/chart-sdk). We are always happy to assist you!