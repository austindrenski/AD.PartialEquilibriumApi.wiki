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
|Supplier |Price|Price & Shock|
|:--------|:---:|:-----------:|
|Retail   |     |        0.989|
|Supplier1|0.996|        0.996|
|Supplier2|0.996|        0.996|
|Supplier3|0.969|        1.018|
|Supplier4|0.996|        0.996|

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
                    true,
                    true,
                    true,
                    true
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
            Console.WriteLine();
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
> i = 0: [ 3e01, 5e01, 6e01, 5e01, 1e02 ] = 2e18
> i = 10: [ 4e01, 2e01, 4e01, 2e01, 9e01 ] = 4e16
> i = 20: [ 2e01, 3e01, 2e00, 1e00, 5e01 ] = 6e14
> i = 30: [ 2e01, 2e01, 2e01, 1e01, 4e01 ] = 9e13
> i = 40: [ 2e01, 2e01, 1e01, 2e01, 3e01 ] = 2e13
> i = 50: [ 2e01, 2e01, 8e00, 2e01, 1e01 ] = 2e13
> i = 60: [ 1e01, 2e01, 2e00, 2e01, 4e00 ] = 6e12
> i = 70: [ 1e01, 2e01, 9e00, 2e01, 9e01 ] = 4e12
> i = 80: [ 1e01, 1e01, 1e01, 1e01, 7e01 ] = 1e12
> i = 90: [ 8e00, 1e01, 1e01, 1e01, 6e01 ] = 4e11
> i = 100: [ 3e-02, 7e00, 7e00, 4e00, 3e01 ] = 1e09
> i = 110: [ 3e-02, 7e00, 7e00, 4e00, 3e01 ] = 1e09
> i = 120: [ 1e-01, 4e00, 4e00, 3e00, 2e01 ] = 1e06
> i = 130: [ 1e-01, 4e00, 4e00, 3e00, 2e01 ] = 1e06
> i = 140: [ 1e-01, 4e00, 4e00, 3e00, 2e01 ] = 1e06
> i = 150: [ 2e00, 2e00, 4e00, 2e00, 2e01 ] = 6e05
> i = 160: [ 2e00, 2e00, 4e00, 2e00, 2e01 ] = 6e05
> i = 170: [ 2e00, 2e00, 2e00, 2e00, 2e01 ] = 5e03
> i = 180: [ 2e00, 2e00, 2e00, 2e00, 2e01 ] = 5e03
> i = 190: [ 2e00, 2e00, 2e00, 2e00, 2e01 ] = 5e03
> i = 200: [ 2e00, 2e00, 2e00, 2e00, 2e01 ] = 5e03
> i = 210: [ 2e00, 2e00, 2e00, 2e00, 2e01 ] = 5e03
> i = 220: [ 1e00, 4e-01, 1e00, 1e00, 2e01 ] = 1e02
> i = 230: [ 1e00, 1e00, 9e-01, 9e-01, 1e01 ] = 6e01
> i = 240: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 7e00
> i = 250: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e00
> i = 260: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 270: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 280: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 290: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 300: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 310: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 320: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 330: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 340: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 350: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 360: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 370: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 380: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 390: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 400: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 410: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 420: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e00
> i = 430: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-01
> i = 440: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 5e-01
> i = 450: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-01
> i = 460: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e-01
> i = 470: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 9e-02
> i = 480: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 490: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 500: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 510: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 520: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 530: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 540: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-02
> i = 550: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 7e-02
> i = 560: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 7e-02
> i = 570: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 5e-02
> i = 580: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-02
> i = 590: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-02
> i = 600: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-02
> i = 610: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-02
> i = 620: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-02
> i = 630: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-02
> i = 640: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e-02
> i = 650: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e-02
> i = 660: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 7e-03
> i = 670: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 4e-03
> i = 680: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-03
> i = 690: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-03
> i = 700: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-03
> i = 710: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e-03
> i = 720: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 730: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 740: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 750: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 760: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 770: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 780: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 790: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 6e-04
> i = 800: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 5e-04
> i = 810: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 5e-04
> i = 820: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 4e-04
> i = 830: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-04
> i = 840: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-04
> i = 850: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-04
> i = 860: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-04
> i = 870: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-04
> i = 880: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e-04
> i = 890: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 1e-04
> i = 900: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 8e-05
> i = 910: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 7e-05
> i = 920: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 5e-05
> i = 930: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-05
> i = 940: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-05
> i = 950: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-05
> i = 960: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-05
> i = 970: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 3e-05
> i = 980: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 2e-05
> i = 990: [ 1e00, 1e00, 1e00, 1e00, 1e01 ] = 9e-06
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
  PriceIndex="0.98957785291906131"
  MarketEquilibrium="7.6710470324797741E-07">
  <Supplier1
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="0.99659633935902414"
    MarketShare="0.25"
    Shock="0"
    ShockedPrice="0.99659633935902414"
    PriceIndex="0.98957785291906131"
    MarketEquilibrium="0.00073244654061910275" />
  <Supplier2
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="0.99647038243052344"
    MarketShare="0.25"
    Shock="0"
    ShockedPrice="0.99647038243052344"
    PriceIndex="0.98957785291906131"
    MarketEquilibrium="-0.00038544036227849965" />
  <Supplier3
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="0.96983735526825865"
    MarketShare="0.25"
    Shock="0.05"
    ShockedPrice="1.0183292230316716"
    PriceIndex="0.98957785291906131"
    MarketEquilibrium="-0.00028555856343803754" />
  <Supplier4
    ElasticityOfSubstitution="4"
    ElasticityOfSupply="5"
    ElasticityOfDemand="-1"
    InitialPrice="1"
    CurrentPrice="0.996511245181634"
    MarketShare="0.25"
    Shock="0"
    ShockedPrice="0.996511245181634"
    PriceIndex="0.98957785291906131"
    MarketEquilibrium="-2.2777233302351263E-05" />
</Retail>
-----------------------------------------------------------------------------------------
```