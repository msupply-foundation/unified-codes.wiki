## UCS Data Updates
Until an Admin interface is added to the Universal Drug Codes Server, data will manually need to be uploaded to the server whenever there are code updates. These are roughly the steps that need to be followed to do so:
* Open the UCS Master Spreadsheet in Excel (https://drive.google.com/drive/folders/180OBUKH7GavVzAWinNOhPpnGmbJOHRUg) and add / edit any products as needed (note - do not remove or reuse any codes - they are live and used by 3rd party systems). 
  * We have a SOP for product definitions and code structure available here: https://drive.google.com/drive/u/1/folders/1cVT5zjdZ8ANELeB2JfKLgXVCAn7OgiH8
  * To generate a new, random UCS, there is a macro that can be activated by selecting a cell and using the key combo `CMD + OPT + U` on a Mac (there will be an equivalent on Windows).
* Export spreadsheet above into .csv format and save (default location the importer looks at is here: `unified-codes/data/v2/products.csv`)
* Follow the instructions [here](https://github.com/openmsupply/unified-codes) to set up and run Dgraph locally (under 'data-loader')
* Send the following GraphQL mutation to localhost:8080/admin: 
```
mutation {
  export(input: {format: "rdf"}) {
    response {
      message
      code
    }
  }
}
```
* At `~/dgraph/export/` there should now be a folder named `dgraph.r<SOMENUMBER>.u<SOMENUMBER>`, inside there will be two gzipped files
  * g01.rdf.gz
  * g01.schema.gz
* Copy these to the live UCS server (the schema may have some invalid predicates at the bottom specifying dgraph types, these need to be manually deleted for now).
e.g: These two lines must be deleted from g01.schema:
```
  <dgraph.type>:[string] @index(exact) .
  <dgraph.graphql.schema>:string .
```
  * The existing version of the schema and data has been saved at the root directory. In future, this is probably a better place to put them: `/var/www/unified-codes/backup`

## On the Server
* Drop the old data `curl -X POST localhost:8080/alter -d '{"drop_all": true}'`
* Using Dgraph's [live loader](https://dgraph.io/docs/deploy/fast-data-loading/live-loader/), send the following command to update Dgraph:
  * `dgraph live -f ./g01.rdf.gz -s ./g01.schema.gz`
* Hopefully if all is good, you should get a message ending in something like the following:
```
Found 1 data file(s) to process
Processing data file "./g01.rdf.gz"
Number of TXs run            : 19
Number of N-Quads processed  : 18020
Time spent                   : 3.03642689s
N-Quads processed per second : 6006
```

NB: It is also possible to directly run the data-loader on the live server with the freshly updated `.csv` file (but if there are any problems with the data it's harder and more stressful to troubleshoot on the server!)