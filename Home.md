# IKON Wiki 
Welcome to the IKON wiki!

## Containerism and Docker 
To deliver software packages efficiently, we use docker. Each software package is capsule in a container and deployed via docker-compose. This page should give you an overview of the different container we use and how they interact with each other.  

### Controller 
The Controller serves the Frontend, also known as IKON Projektor.

### The Data Access Layer (DAL)
The Data Access Layer (DAL) provides access to all the data for the visualization through an API. Additionally, it writes the data provided by the MWC and OpenStreetMaps into the Database. 

### Database (Postgres)
The Database stores the data from the MediaWiki (VIA) and the scraped data from the DFG (Gepris). 

### Compute-Server (topic extraction)
The Compute-Server handles the machine learning tasks. Among other things, it is mainly responsible for the clustering. 

### The MediaWiki Connector (MWC)
The Museum für Naturkunde Berlin (MfN) is providing data through there MediaWiki also known as VIA. The MediaWikiConnector acts as an adapter.  The Adapter handles the login und consumes the MediaWiki API.
