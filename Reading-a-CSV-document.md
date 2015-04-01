### Reading a CSV document 

The code bellow illustrates how to read a CSV document, with the default reading configuration. All the CSV rows and columns will be imported.

````java
String csvPath = "\home\user\document.csv"
CsvDocument document = CsvDocument.read(csvPath);
````

### Skip the header

The code bellow illustrates how to skip parsing the header while reading a CSV document 

````java
String csvPath = "\home\user\document.csv";
CsvConfiguration skipHeaderConfig = new CsvConfiguration(){{
    setSkipHeader(true);
}};
CsvDocument document = CsvDocument.read(csvPath, skipHeaderConfig);
````

### Parse only specific columns

The code bellow illustrates how to read a part of the columns that make up a document. In the example only the first and second column are parsed. The rest of them are ignored.

````java
String csvPath = "\home\user\document.csv";
CsvConfiguration csvConfiguration= new CsvConfiguration(){{
    setColumnIndexesToParse(0, 1);
}};
CsvDocument document = CsvDocument.read(csvPath, csvConfiguration);
````