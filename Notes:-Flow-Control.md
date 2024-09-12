## Part 1: If/Else switches

### Powershell if/else switches

![image](https://github.com/user-attachments/assets/92c49f14-fa1d-4032-85e4-0dfcb7c2b86f)

 - -gt => greater than
 - -lt => less than
 - -ge => greater than or equal to
 - -le => less than or equal to 

![image](https://github.com/user-attachments/assets/31ead027-9385-432a-bc0d-41338b64f7b3)

### Powershell checking empty/null

![image](https://github.com/user-attachments/assets/4ef9102a-1f7a-438b-9c92-c22c06207b61)

### String comparisons with -like

![image](https://github.com/user-attachments/assets/e066430b-67b7-4bb4-b793-a049f4ad7c0f)

### Wildcard Characters

 - * - Match zero or more characters
 - a* - Match aA, ag, and Apple
 - a* - doesn't match banana

? - Match one character in that position
 - ?n matches an, in, and on but not ran

![image](https://github.com/user-attachments/assets/0c82805d-4043-45c1-b128-e702e307eec0)

[] - Match a range of characters or specific characters
 - [a-l]ook matches book, cook, and look but not took
 - [bc] matches book and cook but not hook

### Regex & -match

 - -match checks if string contains regex: `'book' -match 'oo'` returns `true`

![image](https://github.com/user-attachments/assets/ce559a16-a9ea-46dc-8d61-f493008be461)

### -contains

 - -contains checks if a value is in a collection

![image](https://github.com/user-attachments/assets/95e451c9-969a-41ca-9778-d0cfea0d9ba8)

## Part 2 Arrays

### Array Initialization and Count

@ sign is used to define arrays and collections

Count gives number of elements

![image](https://github.com/user-attachments/assets/2839d3ae-0bf9-47d9-aa8a-92734a4f2aa7)

![image](https://github.com/user-attachments/assets/e6c622f6-c5af-4612-8f0b-2b39a5c4f3cf)

### Array Access

Strings are arrays and can be defined with Write-Output

![image](https://github.com/user-attachments/assets/e6b623d7-1d69-414c-b093-b9a3c1e31555)

![image](https://github.com/user-attachments/assets/18a29118-a747-49f1-a1ac-902cc7291bc0)

![image](https://github.com/user-attachments/assets/34f9b3af-64e5-48db-9037-e2ee689275b4)

![image](https://github.com/user-attachments/assets/875f82bf-56e8-4733-acb9-40f737cc77b1)

### Array -join, -contains, -in

![image](https://github.com/user-attachments/assets/34bacde3-df71-4b50-8bbf-5031bbaf4223)

### [pscustomobject]

![image](https://github.com/user-attachments/assets/04bf3067-2943-4552-baf6-83f20509dc6e)

## Part 3 Functions

### Function Definition

![image](https://github.com/user-attachments/assets/ff699d11-5f6e-4f32-a665-26ff96deb586)

### Function Call

![image](https://github.com/user-attachments/assets/7e03398b-6310-4421-afcc-02d4930b5459)

### Dot Notaion

 - Helps call functions from other script files
 - After dot notation, the functions in the other script files can be used in the current script file