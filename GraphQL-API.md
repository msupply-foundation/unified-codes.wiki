We expose a GraphQL API for universal drug codes. This page is intended as a standalone reference guide to querying and retrieving data.

### Query Details
* **Endpoint:** `{GraphQLHost}/graphql`
* **Headers:** `Content-Type: application/json`
* **Body:** ``{
	"query": [GRAPHQL_QUERY]
	"operationName": [OPERATION_NAME] 
}``


### Tips on Querying
When building queries/testing against this API it is recommended to use a GraphQL client that does schema introspection (e.g. Insomnia/GraphiQL) for schema visibility and syntax highlighting/correction.

As these are all GraphQL requests, you may specify as many or as few properties (per the schema) as you require. Note that both children and properties are recursive and will need to be specified to the necessary depth as required in the query.

### Examples
Below are some sample GraphQL queries that can be executed against the API, with corresponding sample responses.

<table>
<tr>
<th>Description</th>
<th>Sample Query</th>
<th>Sample Response</th>
</tr>
<tr>
<td>Finds a specific product and its properties via exact code.</td>
<td><pre>
query GetProductsByCode {
  entity (code: "GH89P98W") {
    code 
    description
  }
}
</pre></td>
<td><pre>
{
  "data": {
    "entity": {
      "code": "GH89P98W",
      "description": "Paracetamol"
    }
  }
}
</pre></td>
</tr>
<tr>
<td>Adding interactions to an entity request will retrieve drug interaction data from rxnav.</td>
<td><pre>
query GetInteractionsByUC {
  entity (code: "3692b4bf") {
    code 
    description
    interactions {
      name
      description
      severity
      source
      rxcui
    }
  }
}
</pre></td>
<td><pre>
{
  "data": {
    "entity": {
      "code": "3692b4bf",
      "description": "Amoxicillin 500mg capsule",
      "interactions": [
        {
          "name": "Leuprolide",
          "description": "Leuprolide may decrease the excr...[Trimmed]",
          "severity": "N/A",
          "source": "DrugBank",
          "rxcui": "42375"
        },
        [...]
      ]
    }
  }
}
</pre></td>
</tr>
<tr>
<td>
An optional filter parameter `type` is available when requesting products to specify what entity types to retrieve. <br /><br />
Valid values include: 
<pre>
drug
medicinal_product
form_category 
form
unit_of_use
</pre>
</td>
<td><pre>
query GetProductsByType {
  entities (     
    filter: 
    { 
      type: "drug" 
    }
    offset: 0,
    first: 10
  ) 
  {
    data {
      code 
      description
      type
    }
  }
}
</pre></td>
<td><pre>
{
    "data": {
        "entities": {
            "data": [
                {
                    "code": "c7750265",
                    "description": "Abacavir",
                    "type": "drug"
                },
                {
                    "code": "10c9701f",
                    "description": "Abacavir/Lamivudine",
                    "type": "drug"
                },
                {
                    "code": "33d71824",
                    "description": "Acetazolamide",
                    "type": "drug"
                },
                {
                    "code": "7c8c2b5b",
                    "description": "Acetic Acid",
                    "type": "drug"
                },
                [...]
            ]
        }
    }
}
</pre></td>
</tr>
<tr>
<td>
A parameterless query for entities will default to returning all drugs.
</td>
<td><pre>
query GetAllProducts {
  entities (
    filter: 
    { }
    offset: 0,
    first: 10
  )
  {
    data {
    # medicinal_product
    code 
    description
    type,
    interactions {
      name
    }
    properties {
      type
      value
      properties {
        type
        value
      }
    }
    children {
      # form_category
      code 
      description
      type
      properties {
        type
        value
      }
      children {
        # form
        code 
        description
        type
        children {
          # unit_of_use
          code 
          description
          type
          properties {
            type
            value
          }
          children {
            # product_pack
            code 
            description
            type
            properties {
              type
              value
              properties {
                type
                value
              }
            }
          }
        }
      }
    }
    }
  }
}
</pre></td>
<td><pre>
{
  "data": {
    "entities": [
      {
        "code": "GH89P98W",
        "description": "Paracetamol",
        "type": "medicinal_product",
        "properties": [
          {
            "type": "ddd",
            "value": "3g"
          },
          {
            "type": "atc_code",
            "value": "N02BE01"
          }
        ],
        "children": [
          "code": null,
          "description": "Paracetamol oral",
          "type": "form_category",
          "properties": null,
          "children": [ 
            [...]
          ]
        ],
      },
      {  
        "code": "QFWR9789",
        "description": "Amoxicillin",
        "type": "medicinal_product",
        "properties": [ 
          [...]
        ],
        "children": [ 
          [...]
        ]
      }
    ]
  }
}
</pre></td>
</tr>
</table>
