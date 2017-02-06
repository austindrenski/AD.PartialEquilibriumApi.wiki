This example looks at the effect of a 5 % price shock on one supplier in a sector where four suppliers initially have equal market shares.
* [Inputs](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Example-Model#inputs)
* [Results](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Example-Model#results)
* [Code](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Example-Model#code)
* [Console output](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Example-Model#console-output)

## Inputs
|Parameter                 |Value|
|:-------------------------|----:|
|Elasticity of substitution| 4.00|
|Elasticity of supply      | 5.00|
|Elasticity of demand      |-1.00|
|Initial price             | 1.00|
|Current price             | 1.00|
|Market share              | 0.25|
|Shock (only Supplier3)    | 0.05|

## Results
|Supplier |Price   |Price & Shock|
|:--------|:------:|:-----------:|
|Retail   |        |     1.000731|
|Supplier1|1.000000|     1.000000|
|Supplier2|1.000000|     1.000000|
|Supplier3|1.002937|     1.002939|
|Supplier4|1.000000|     1.000000|

## Code
```C#
using System;
using System.IO;
using System.Linq;
using System.Xml;
using System.Xml.Linq;
using AD.IO;
using AD.PartialEquilibriumApi.Optimization;

namespace AD.PartialEquilibriumApi.Example
{
    public static class Example
    {
        public static void Example1()
        {
            XmlFilePath structureFile = CreateTempXmlFile();
            DelimitedFilePath dataFile = CreateTempCsvFile();

            // Read in the model and the data.
            XElement model = XElement.Load(structureFile)
                                     .DefineAttributeData(dataFile);

            // Set the current prices.
            model.SetCurrentPrices(model.DescendantsAndSelf()
                                        .Select(x => x.InitialPrice())
                                        .ToArray());

            // Apply the price shocks.
            model.ShockAllPrices();

            // Calculate the price indices.
            model.CalculatePriceIndex();

            // Calculate the market equilibrium starting on the root.
            model.CalculateRootMarketEquilibrium();

            // Create boolean vector indicating which nodes (in document-order) are variable.
            bool[] variables =
                new bool[]
                {
                    false,
                    false,
                    false,
                    true,
                    false
                };

            // Create the objective function.
            Func<double[], double> objectiveFunction =
                x =>
                {
                    // Update current prices to the argument vector.
                    // Result: x[i] if variables[i] is true
                    model.SetCurrentPrices(x, variables);
                    // Shock the current prices:
                    // Result: currentPrice * (1 + shock)
                    model.ShockAllPrices();
                    // Calculate a price index for the sector:
                    // Result: [Σ marketShare[i] * (price[i] ^ (1 - elasticityOfSubstitution[i])] ^ [1 / (1 - elasticityOfSubstitution)]
                    model.CalculatePriceIndex();
                    // Caclulate the market equilibrium. Zero means equilibrium.
                    // [shockedPrice ^ elasticityOfSupply] - [(priceIndex ^ (elasticityOfSubstitution + elasticityOfDemand)) / (initialPrice ^ elasticityOfSubstitution)]
                    model.CalculateRootMarketEquilibrium();
                    // Return the sector's equilibrium value to the caller.
                    return model.MarketEquilibrium();
                };

            // Set up the simplex solver.
            Simplex simplex =
                new Simplex(
                    numberOfSolutions: 5,
                    dimensions: 5,
                    lowerBound: 0,
                    upperBound: 100,
                    iterations: 1000,
                    objectiveFunction: x => objectiveFunction(x));

            // Find the minimum solution.
            Solution solution = simplex.Minimize();

            // Update the XML tree one more time with the optimal result.
            double[] result = solution.Vector;
            model.SetCurrentPrices(result, variables);
            model.ShockAllPrices();
            model.CalculatePriceIndex();
            model.CalculateRootMarketEquilibrium();

            // Print the results.
            Console.WriteLine("-----------------------------------------------------------------------------------------");
            XmlWriterSettings settings = new XmlWriterSettings
            {
                Indent = true,
                NewLineOnAttributes = true
            };
            using (XmlWriter writer = XmlWriter.Create(Console.Out, settings))
            {
                model.WriteTo(writer);
            }
            Console.WriteLine("-----------------------------------------------------------------------------------------");
            Console.ReadLine();
        }

        private static XmlFilePath CreateTempXmlFile()
        {
            string xml = Path.ChangeExtension(Path.GetTempFileName(), ".xml");
            using (StreamWriter writer = new StreamWriter(xml))
            {
                writer.WriteLine(
                    @"<Retail>
                        <Supplier1 />
                        <Supplier2 />
                        <Supplier3 />
                        <Supplier4 />
                      </Retail>");
            }
            return new XmlFilePath(xml);
        }

        private static DelimitedFilePath CreateTempCsvFile()
        {
            string csv = Path.ChangeExtension(Path.GetTempFileName(), ".csv");
            using (StreamWriter writer = new StreamWriter(csv))
            {
                writer.WriteLine("ElasticityOfSubstitution,ElasticityOfSupply,ElasticityOfDemand,InitialPrice,CurrentPrice,MarketShare,Shock");
                writer.WriteLine("4,5,-1,1.0,1.0,1.00,0.00");
                writer.WriteLine("4,5,-1,1.0,1.0,0.25,0.00");
                writer.WriteLine("4,5,-1,1.0,1.0,0.25,0.00");
                writer.WriteLine("4,5,-1,1.0,1.0,0.25,0.05");
                writer.WriteLine("4,5,-1,1.0,1.0,0.25,0.00");
            }
            return new DelimitedFilePath(csv, ',');
        }
    }
}
```

## Console output
```XML
> i = 0: [ 3e00, 9e01, 1e02, 7e01, 3e01 ] = 1e05
> i = 10: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 20: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 30: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 40: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 50: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 60: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 70: [ 5e-01, 8e01, 9e01, 8e01, 4e01 ] = 3e01
> i = 80: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 90: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 100: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 110: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 120: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 130: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 140: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 150: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 160: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 170: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 180: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 190: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 200: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 210: [ 7e-01, 8e01, 9e01, 7e01, 4e01 ] = 9e00
> i = 220: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 4e-01
> i = 230: [ 9e-01, 8e01, 9e01, 7e01, 4e01 ] = 1e-01
> i = 240: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 1e-02
> i = 250: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 260: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 270: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 280: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 290: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 300: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 310: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 320: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 330: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 340: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 350: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 360: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 370: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 380: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 390: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 400: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 410: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 420: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 430: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 440: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 450: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 460: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 470: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 480: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 490: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 500: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 510: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 520: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 530: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 540: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 550: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 560: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 570: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 580: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 590: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 600: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 610: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 620: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 630: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 640: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 650: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 660: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 670: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 680: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 690: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 700: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 710: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 720: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 730: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 740: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 750: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 760: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 770: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 780: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 790: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 800: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 810: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 820: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 830: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 840: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 850: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 860: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 870: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 880: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 890: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 900: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 910: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 920: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 930: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 940: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 950: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 960: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 970: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 980: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
> i = 990: [ 1e00, 8e01, 9e01, 7e01, 5e01 ] = 2e-03
-----------------------------------------------------------------------------------------
<?xml version="1.0" encoding="IBM437"?>
<Retail
  ElasticityOfSubstitution="4"
  ElasticityOfSupply="5"
  ElasticityOfDemand="-1"
  InitialPrice="1"
  CurrentPrice="1"
  MarketShare="1"
  Shock="0"
  ShockedPrice="1"
  PriceIndex="0.99253242009291254"
  MarketEquilibrium="0.0015166684748054837" >
  <Supplier1
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="1"
    MarketShare="0.25"
    Shock="0"
    ShockedPrice="1"
    PriceIndex="0.99253242009291254"
    MarketEquilibrium="0.02223586189998028" />
  <Supplier2
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="1"
    MarketShare="0.25"
    Shock="0"
    ShockedPrice="1"
    PriceIndex="0.99253242009291254"
    MarketEquilibrium="0.02223586189998028" />
  <Supplier3
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="0.97139584228614984"
    MarketShare="0.25"
    Shock="0.05"
    ShockedPrice="1.0199656344004573"
    PriceIndex="0.99253242009291254"
    MarketEquilibrium="0.0057764878170476486" />
  <Supplier4
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="1"
    MarketShare="0.25"
    Shock="0"
    ShockedPrice="1"
    PriceIndex="0.99253242009291254"
    MarketEquilibrium="0.02223586189998028" />
</Retail>
-----------------------------------------------------------------------------------------
```