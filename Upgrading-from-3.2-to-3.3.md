## OCMS Config Updates
TBD

## Repository Updates
Address Book JSON structure changed. Address book now has the structure:
> {
>   "phoneContactBook":
>         {"contacts":[
>              {"username":null,"emailAddress":"null","note":null},
>              {"username":null,"emailAddress":"null","note":null}
>            ]
>         },
>   "emailContactBook":
>         {"contacts":[
>              {"username":null,"emailAddress":"null","note":null},
>              {"username":null,"emailAddress":"null","note":null}
>           ]
>         }
> }
The previous structure consisted of only the contacts JSON. A script will need to be created to convert a client's old phone book to the new version