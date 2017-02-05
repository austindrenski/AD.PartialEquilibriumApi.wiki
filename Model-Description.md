This page describes the organization of an ExPEM-type model. Each model is defined in four components:

1. [Structure](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Model-Description#1-structure)
2. [Data](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Model-Description#1-data)
3. [Equations](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Model-Description#1-equations)
4. [Solver](https://github.com/austindrenski/AD.PartialEquilibriumApi/wiki/Model-Description#2-solver)

### 1. Structure
The structure of an ExPEM-type model is described by an XML tree. For example, a model with one downstream sector made up of three upstream sectors would be defined as:
```XML
<!--- ModelDescription.xml ---!>
<?xml version="1.0" encoding="UTF-8"?>
<downstream1>
  <upstream1 />
  <upstream2 />
  <upstream3 />
</downstream1>
```
If each upstream sector was itself made up of two upstream sectors, then:
```XML
<!--- ModelDescription.xml ---!>
<?xml version="1.0" encoding="UTF-8"?>
<Downstream1>
  <Upstream1 />
    <SecondUpstream1 />
    <SecondUpstream2 />
  <Upstream2 />
    <SecondUpstream1 />
    <SecondUpstream2 />
  <Upstream3 />
    <SecondUpstream1 />
    <SecondUpstream2 />
</Downstream1>
```
These models are parsed in document-order, meaning:
```XML
1.  <Downstream1 />
2.  <Upstream1 />
3.  <SecondUpstream1 />
4.  <SecondUpstream2 />
5.  <Upstream2 />
6.  <SecondUpstream1 />
7.  <SecondUpstream2 />
8.  <Upstream3 />
9.  <SecondUpstream1 />
10. <SecondUpstream2 />
```

### 2. Data
Data is read into the model from a delimited file that (1) contains a header row, and (2) follows the document-order described above. A data file containing prices and market shares would be formatted as: 
```
Price,MarketShare
1.0,1.00
1.0,0.25
1.0,0.50
1.0,0.50
1.0,0.25
1.0,0.50
1.0,0.50
1.0,0.50
1.0,0.50
1.0,0.50
```
