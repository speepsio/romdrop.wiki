### Load Scaling - Uncorrected Load RAM Addresses for Logging

Load scaling is best adjusted using uncorrected load versus the corrected load PID available thru OBD. To log uncorrected load, you must long with mode 23, and use the direct address of the parameter. Below is the list of direct addresses for all supported ROMs on this platform. It's not alphabetized, just use [CMD-F]/[CTRL-F] in your browser to search for your calibration.  
  

Add to logcfg.txt:  
paramname = LOAD_UNCORR  
mode = 0x23  
paramid = ENTER RAM ADDR HERE  
isfloat = 1  

|Cal-ID | RAM Addr|
|-------|---------|
|lf5deg|0xffff6e68|
|lfaceb|0xffff6e80|
|l831eg|0xffff6e58|
|lfdmea|0xffff6ea0|
|lsyaea|0xffff6e54|
|l831ef|0xffff6e58|
|l831ed|0xffff6e54|
|lfmaec|0xffff6ed4|
|lfg3en|0xffff6e54|
|lfmaeb|0xffff6ed4|
|l831ee|0xffff6e54|
|lfaaeb|0xffff6e80|
|lf5beg|0xffff6e68|
|lfmae0|0xffff6ed4|
|lfg3ek|0xffff6e50|
|lflweb|0xffff6eec|
|lfdkeb|0xffff6ea4|
|lfg1ek|0xffff6e50|
|lfn3er|0xffff6e54|
|lflnec|0xffff6ed4|
|lfdpec|0xffff6ea4|
|lf6je0|0xffff6e58|
|lf9xeb|0xffff6e80|
|lfj1ee|0xffff6e58|
|lflpea|0xffff6ed4|
|lfdlec|0xffff6ea4|
|lfg2el|0xffff6e50|
|lfg8eg|0xffff6e58|
|lflpec|0xffff6ed4|
|lfabeb|0xffff6e80|
|lflrea|0xffff6ed4|
|lfj1ef|0xffff6e58|
|lfn4ep|0xffff6e54|
|lfg8ef|0xffff6e58|
|lflpeb|0xffff6ed4|
|lf4weg|0xffff6e68|
|lflmed|0xffff6ed4|
|lfg2em|0xffff6e54|
|lfdneb|0xffff6ea4|
|lfj5eg|0xffff6e58|
|lflpe0|0xffff6ed4|
|lfj1ec|0xffff6e54|
|lflmea|0xffff6ed4|
|lf5aeg|0xffff6e68|
|lflmec|0xffff6ed4|
|lfg2ej|0xffff6e50|
|lf5ceg|0xffff6e68|
|lf8hed|0xffff6e60|
|lfdjea|0xffff6ea0|
|lflped|0xffff6ed4|
|lflveb|0xffff6eec|
|lfg2ef|0xffff6e54|
|lfzze0|0xffff6e54|
|lf9kec|0xffff6e70|
|lfg2eg|0xffff6e58|
|lfg2ep|0xffff6e54|
|lfgkec|0xffff6eb0|
|lfg2ee|0xffff6e54|
|lffded|0xffff6eb0|
|lflxec|0xffff6ed4|
|lf9tee|0xffff6e90|
|lfh9ec|0xffff6e54|
|lfgmee|0xffff6eb4|
|lfmsea|0xffff6ee4|
|lfgpef|0xffff6eb4|
|lflxe0|0xffff6ed4|
|lf9veb|0xffff6e80|
|lfh9ef|0xffff6e58|
|lfn4ek|0xffff6e50|
|lflgec|0xffff6ee4|
|lfzzea|0xffff6e54|
|l862ed|0xffff6eb0|
|lfh9ee|0xffff6e58|
|lfleec|0xffff6f14|
|lfgmec|0xffff6eb0|
|lfh9ed|0xffff6e54|
|lf9red|0xffff6e90|
|lfgked|0xffff6eb0|
|lfakeb|0xffff6e70|
|lfg3ee|0xffff6e54|
|lffeee|0xffff6eb0|
|lfn5en|0xffff6e54|
|lfglef|0xffff6eb4|
|lfg3ef|0xffff6e54|
|lfg3eg|0xffff6e58|
|lfg1er|0xffff6e54|
|lfgnee|0xffff6eb4|
|l843ec|0xffff6e70|
|lfg9eh|0xffff6e58|
|lffced|0xffff6eb0|
|lfg7eg|0xffff6e58|
|lf9hee|0xffff6e88|
|lf9hed|0xffff6e70|
|lfgjed|0xffff6eb0|
|lf4xeg|0xffff6e68|
|lf9sed|0xffff6e90|
|lf9web|0xffff6e80|
|lfg7ed|0xffff6e54|
|lf4xee|0xffff6e68|
|lf9jed|0xffff6e70|
|lf4xed|0xffff6e68|
|lfgnec|0xffff6eb0|

