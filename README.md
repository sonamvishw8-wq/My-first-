# My-first-
Cyber security project 

#!/bin/blash

echo "#########@@@@@@######$$$$
echo "CAESER CIPHER ENCRYPT / DECRYPT "
echo "##########@@@@@@@@@#########

echo "please select 1 to encrypt and 2 to decrypt"
echo "1 Encryption 2 Decryption"
echo "please provide the value:"
read ch

if [ $ch -eq 1]
then

echo "please provide the text to Encrypt:"
read enc
echo "Encrypted value = $(echo $enc | tr 'a-zA-Z' 'd-za-cD-ZA-C' )

else
echo "please provide the text to Decrypt:"
read dec

echo "DECRYPTED VALUE = $(echo $dec | tr 'd-za-cD-ZA-C' 'a-z-A-Z' )

fi



