import os 
def  run ( **args ): 
print ( "[*] En el módulo dirlister" ) 
files = os.listdir( "." ) 
return  str (files)
