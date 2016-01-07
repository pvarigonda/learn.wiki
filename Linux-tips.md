# How to Base64 encode and decode command line

`$ openssl enc -base64 <<< Hello`  
`SGVsbG8K`

`$ openssl enc -base64  -d <<< SGVsbG8K`  
`Hello`

# Search files command line
`find  ./myfolder -name "*.template" `