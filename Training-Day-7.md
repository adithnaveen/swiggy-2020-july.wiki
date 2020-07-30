
by default look for cloud 
> aws configure 

`aws dynamodb create-table \`
    `--table-name Music2 \`
    `--attribute-definitions \`
        `AttributeName=Artist,AttributeType=S \`
        `AttributeName=SongTitle,AttributeType=S \`
    `--key-schema \`
        `AttributeName=Artist,KeyType=HASH \`
        `AttributeName=SongTitle,KeyType=RANGE \`
`--provisioned-throughput \`
        `ReadCapacityUnits=10,WriteCapacityUnits=5 \`
`--endpoint-url http://localhost:8000`




`$ aws dynamodb list-tables  --endpoint-url http://localhost:8000`


`>  aws dynamodb describe-table --table-name Music2 | grep TableStatus --endpoint-url http://localhost:8000`







-----------------store item------------
Artist - partitined key 
SongTitle - sort key 
---------------------------------------
`aws dynamodb put-item \`
`--table-name Music2  \`
`--item \`
    `'{"Artist": {"S": "No One You Know"}, "SongTitle": {"S": "Call Me Today"}, "AlbumTitle": {"S": "Somewhat Famous"}, "Awards": {"N": "1"}}' --endpoint-url http://localhost:8000`


`aws dynamodb put-item \`
    `--table-name Music2 \`
    `--item \`
    `'{"Artist": {"S": "Acme Band"}, "SongTitle": {"S": "Happy Day"}, "AlbumTitle": {"S": "Songs About Life"}, "Awards": {"N": "10"} }' --endpoint-url http://localhost:8000`



-- read 

`aws dynamodb get-item --consistent-read \`
    `--table-name Music2 \`
    `--key '{ "Artist": {"S": "Acme Band"}, "SongTitle": {"S": "Happy Day"}}' --endpoint-url http://localhost:8000`
 
-- update 


`aws dynamodb update-item \`
    `--table-name Music2 \`
    `--key '{ "Artist": {"S": "Acme Band"}, "SongTitle": {"S": "Happy Day"}}' \`
    `--update-expression "SET AlbumTitle = :newval" \`
    `--expression-attribute-values '{":newval":{"S":"Updated Album Title"}}' \`
    `--return-values ALL_NEW --endpoint-url http://localhost:8000`
            

-- Query 
-----------------------------------



`aws dynamodb query \`
    `--table-name Music2 \`
    `--key-condition-expression "Artist = :name" \`
    `--expression-attribute-values  '{":name":{"S":"Acme Band"}}'  --endpoint-url http://localhost:8000`

            
creating secondary index 
------------------------------------------
`aws dynamodb update-table \`
    `--table-name Music2 \`
    `--attribute-definitions AttributeName=AlbumTitle,AttributeType=S \`
    `--global-secondary-index-updates \`
    `"[{\"Create\":{\"IndexName\": \"AlbumTitle-index\",\"KeySchema\":[{\"AttributeName\":\"AlbumTitle\",\"KeyType\":\"HASH\"}], \`
    `\"ProvisionedThroughput\": {\"ReadCapacityUnits\": 10, \"WriteCapacityUnits\": 5      },\"Projection\":{\"ProjectionType\":\"ALL\"}}}]" --endpoint-url http://localhost:8000`


            
 aws dynamodb describe-table --table-name Music2 --endpoint-url http://localhost:8000  | grep IndexStatus


` aws dynamodb query \`
    `--table-name Music2 \`
    `--index-name AlbumTitle-index \`
    `--key-condition-expression "AlbumTitle = :name" \`
    `--expression-attribute-values  '{":name":{"S":"Somewhat Famous"}}'  --endpoint-url http://localhost:8000 `

            


`aws dynamodb get-item --consistent-read \`
    `--table-name Music3 \`
    `--key '{ "Artist": {"S": "Sonu Nigam"}, "SongTitle": {"S": "Hello Again"}}' --endpoint-url http://localhost:8000`
 
