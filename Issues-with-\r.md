# Trouble with . javame.sh
## Error: 
<p> -bash: $'\r': command not found <br>
-bash: javame.sh: line 10: syntax error near unexpected token `elif' <br>
'bash: javame.sh: line 10: `elif [ $1 == "new" ] && [ $# -gt 2 ] <\p>

# Execute this command, this will fix the CRLF file formatted by windows filesystem

<p> tr -d '\r' < javame.sh > javame2.sh ; rm javame.sh ; mv javame2.sh javame.sh<\p>

<p> Then, you will be able to execute the script. <\p>

# Install a command to automatically convert CRLF files (Windows) to LF files (Unix)
<p> sudo apt-get install dos2unix <\p>
<p> Then, exit and relauch bash, and type the command : dos2unix [file] <\p>
