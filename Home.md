# Trouble with . javame.sh
## Error: 
<p> -bash: $'\r': command not found <br>
-bash: javame.sh: line 10: syntax error near unexpected token `elif' <br>
'bash: javame.sh: line 10: `elif [ $1 == "new" ] && [ $# -gt 2 ] <p>

# Execute this command, this will fix the CRLF file formatting from windows 

<p> tr -d '\r' < javame.sh > javame2.sh ; rm javame.sh ; mv javame2.sh javame.sh<p>

<p> Then, you will be able to execute the script. <p>
