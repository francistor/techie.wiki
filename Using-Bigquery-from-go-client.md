The following snippet contains the most common operations.

A google cloud project is needed, with an user account with permissions for BigQuery. The Service Account is created in the `Service Accounts` IAM page, but assignment of permissions is done in the main IAM page: the Service Account has to be set up as another principal, and then assigning the roles. `BigQuery Admin` was used in the example below.

A key file must be generated for that service account and stored locally in .JSON format. Do this in `Service Account --> Keys.`

Take into account that a newly created Table is not available for insertion until some unspecified time after that. Even more importantly, if a Table is deleted, when created again it is not usable. So, the code below **IS NOT IDEMPOTENT**.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"

	"cloud.google.com/go/bigquery"
	"google.golang.org/api/googleapi"
	"google.golang.org/api/iterator"
	"google.golang.org/api/option"
)

var cleanup = true

func main() {

	ctx := context.Background()

	// Create a service account, generate a key in JSON format and download
	// The service account should have permissions for Bigquery.
	// Those are assigned in the Google Console, not in the service accounts page,
	// but in the main IAM principals page.
	options := option.WithCredentialsFile("operating-spot-389516-3be2d6c8df4f.json")

	// Create the bigquery client. It will not report any errors until really used
	client, err := bigquery.NewClient(ctx, "operating-spot-389516", options)
	if err != nil {
		fmt.Println(err)
		return
	}

	// Parmetrize the names of the dataset and the store
	datasetName := "store2"
	tableName := "table2"

	// These are references. No error occurs if the dataset or the table do not 
	// exist
	myDataset := client.Dataset(datasetName)
	myTable := myDataset.Table(tableName)

	// To capture detailed errors
	var googleError *googleapi.Error

	// Create dataset if it does not exist
	_, err = myDataset.Metadata(ctx)
	if err != nil {
		if ok := errors.As(err, &googleError); ok {
			if googleError.Code == 404 {
				fmt.Println("creating the dataset ...")
				if err = myDataset.Create(ctx, nil); err != nil {
					fmt.Println("could not create the dataset", err)
					return
				}
				fmt.Println("done.")
			}
		}
	} else {
		fmt.Println("dataset already exists")
	}

	// Create table if it does not exit
	_, err = myTable.Metadata(ctx)
	if err != nil {
		if ok := errors.As(err, &googleError); ok {
			if googleError.Code == 404 {
				fmt.Println("creating the table ...")
				cdrSchema := bigquery.Schema{
					{Name: "Event-Timestamp", Required: true, Type: bigquery.TimestampFieldType},
					{Name: "Acct-Session-Id", Required: true, Type: bigquery.StringFieldType},
					{Name: "NAS-IP-Address", Required: false, Type: bigquery.StringFieldType},
					{Name: "NAS-Port", Required: false, Type: bigquery.IntegerFieldType},
					{Name: "User-Name", Required: false, Type: bigquery.StringFieldType},
					{Name: "Acct-Session-Time", Required: false, Type: bigquery.IntegerFieldType},
					{Name: "Acct-Status-Type", Required: false, Type: bigquery.IntegerFieldType},
				}
				if err = myTable.Create(ctx, &bigquery.TableMetadata{Schema: cdrSchema}); err != nil {
					fmt.Println("could not create the table", err)
					return
				} else {
					fmt.Println("wait for some time until doing insertions")
					return
				}
			}
		}
	} else {
		fmt.Println("table already exists")
	}

	defer client.Close()

	// Create a Row to insert. Must be of a type that implements
	// the ValueSaver iterface
	cdr := CDR{}
	cdr.AddField("Event-Timestamp", time.Now())
	cdr.AddField("Acct-Session-Id", "session-new")
	cdr.AddField("NAS-IP-Address", "12.13.14.15")
	cdr.AddField("NAS-Port", 1001)
	cdr.AddField("User-Name", "perico@palotes.com")
	cdr.AddField("Acct-Session-Time", 3600)
	cdr.AddField("Acct-Status-Type", 2)

	items := []*CDR{&cdr}

	u := myTable.Inserter()
	err = u.Put(ctx, items)
	if err != nil {
		fmt.Println("error inserting: ", err)
	} else {
		fmt.Println("row inserted")
	}

	// Build a query
	q := client.Query("SELECT * FROM operating-spot-389516. " + datasetName + "." + tableName)

	// Execute the query inline. It is also possible to start a Job and look for the results later
	it, err := q.Read(ctx)
	if err != nil {
		fmt.Println("Error executing operation: ", err)
		return
	}

	// Iterate over the results
	for {
		var values []bigquery.Value
		err := it.Next(&values)
		if err == iterator.Done {
			break
		}
		if err != nil {
			fmt.Println("Error getting the results: ", err)
		}
		for i, v := range values {
			fmt.Printf("%d %T %v\n", i, v, v)
		}
		if v, ok := values[4].(time.Time); !ok {
			fmt.Printf("could not cast")
		} else {
			fmt.Printf("%v\n", v)
		}
	}

	// Cleanup
	if cleanup {
		datasetsIt := client.Datasets(ctx)
		for {
			if dataset, err := datasetsIt.Next(); err != nil {
				if err == iterator.Done {
					break
				}
				fmt.Println("error iterating over datasets ", err)
			} else {
				dataset.DeleteWithContents(ctx)
				fmt.Println("dataset deleted")
			}
		}
	}

}

// Definition of the data to be inserted, implementing the ValueSaver interface
type CDR struct {
	fields map[string]bigquery.Value
}

// For the ValueSaver interface
// Must return a map of the field names to an interface, plus the id of the insertion (use NoDeupeId here)
func (cdr *CDR) Save() (map[string]bigquery.Value, string, error) {
	return cdr.fields, bigquery.NoDedupeID, nil
}

// Internal helper
func (cdr *CDR) AddField(key string, value bigquery.Value) {
	if cdr.fields == nil {
		cdr.fields = make(map[string]bigquery.Value)
	}
	cdr.fields[key] = value
}
```