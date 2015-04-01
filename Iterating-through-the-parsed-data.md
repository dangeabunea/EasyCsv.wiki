After reading a CSV document, the next step is to iterate through the information. The CsvDocument class is made up of CsvRow objects. Each CsvRow object is made up of CsvColumn objects. With this in mind, lets dive into some examples.

### Reading columns values as String

````java
...
CsvDocument document = CsvDocument.read(csvPath, skipHeaderConfig);
for (CsvRow row : document .getCsvRows()){
    System.out.println("###");
    for(int i=0;i<row.getNumberOfColumns();i++){
        System.out.print(row.getColumnAtIndex(i).getColumnValue());
    }
}
````