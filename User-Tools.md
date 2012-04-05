# Useful tools

# Upload Makefile

    PASS=XXX
    PLAYERNO=XXX
    IP=XXX.XXX.XXX.XXX
    CODE=XXX.lua
    
    all:
            (echo ; echo j; echo ${PLAYERNO}; echo ${PASS}; echo b; cat ${CODE}; echo ; echo .; echo r; echo q) | netcat ${IP} 1234