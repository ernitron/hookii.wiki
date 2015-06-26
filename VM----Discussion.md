Riporto un 3D tra Sim e me sul tema VM.

SIM: 

Avete una solo istanza o potete attivare nginx come load balancer su diversi servers?
La seconda soluzione é la virtualizzazione: un solo server fisico, + VMs e un load balancer.

ERNI:

Ho sempre polemizzato parecchio con chi sosteneva che funziona meglio un frontend (nginx o apache) e i backend su VM soprattutto se girano sulla stessa macchina fisica. E' intuitivo (secondo la mia intuizione) che è più lento. Oltre al contest switch di processo hai quello della VM e alla fine scala quanto il numero di core della cpu. E' più flessibile ma ovviamente meno prestante.

Comunque a te (e solo a te ;) rivelo la configurazione di hookii. Tienti forte...

nginx adesso serve (in reverse proxy ma è la normale configurazione) i backend php-fpm che a loro volta parlano con il db (mysql). Il numero di workers è determinato automaticamente ma di solito si aggira sui 5 processi nginx e altrettanti php. Mysql è il collo di bottiglia ;)

Tutto su una macchinetta da 1GB e su un core solo in VM su digitalocean (ubuntu server 14.04 a 64bit). Quindi il loadbalancer proprio non serve e secondo me con un paio di VM all'interno di una VM si siede completamente ;)

Scalare questa architettura prima di avere una dotazione di ram seria (diciamo 16/32GB di RAM) e almeno un quad core è abbastanza inutile imho.

Poi ci sono alcune ottimizzazioni che si possono fare ma questo è un altro discorso e richiede sistemisti esperti e professionali e molto più tempo.