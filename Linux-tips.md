###  How to Base64 encode and decode command line

`$ openssl enc -base64 <<< Hello`  
`SGVsbG8K`

`$ openssl enc -base64  -d <<< SGVsbG8K`  
`Hello`

**Alternatively, you can encode and decode as follows:**

`$ echo -n inputString | openssl base64`

-n for suppress new line in output

remember to escape special chars in your input with \

`$ echo encodedString | openssl base4 -d`


### Search files command line
`find  ./myfolder -name "*.template" `

### Find Red Hat Linux version
`cat /etc/redhat-release`