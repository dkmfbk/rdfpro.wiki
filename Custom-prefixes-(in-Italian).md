Tutto quello che si mette in etc/rdfpro.prefixes estende / fa override
dei binding builtin in RDFpro.

Nel caso serva lavorare con più binding per lo stesso prefisso su stessa
macchina (vedi gaf: su dkm-server-1) si possono creare più file
rdfpro.prefixes (e.g. in directory dataset diversi) e passare quello da
usare a RDFpro con

    export RDFPRO_CLASSPATH=/full/path/to/directory/with/rdfpro.properties

Da li in poi tutte le chiamate a RDFpro useranno prioritariamente i
prefissi nel file al path specificato (finchè non si cambia
RDFPRO_CLASSPATH).
