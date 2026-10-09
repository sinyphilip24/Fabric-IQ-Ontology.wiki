**Project Objectives**

* Prepare a Microsoft Fabric workspace with required services, including Lakehouse, Eventhouse, and Ontology (preview).

* Build a business-centric ontology by defining core entity types such as Store, Products, SaleEvent, and Freezer.

* ind static data from OneLake tables and time-series data from Eventhouse to ontology entities.

* Create meaningful relationships between entities to represent real business processes (for example, Store has SaleEvent and Store operates Freezer).

* Explore and validate the ontology using entity instances, relationship graphs, and query builder filters.

* Enable natural language querying by integrating the ontology with a Fabric Data Agent (preview).


Architecture

Component	Role in the lab
Fabric workspace Fabric IQ Ontology\<number>	Contains all the items for the lab
Lakehouse IQ_Lakehouse	Static data: locations, products, suppliers, inventory positions, shipments, refrigeration units
Eventhouse TelemetryDataEH (KQL database)	Streaming data: RefrigerationTelemetry table
Semantic model SalesReport	Sales transactions and measures (Gross Margin %, Net Sales)
Ontology RetailSalesOntology	Business entity types, relationships, metadata, and rules bound to the data
Graph model	Materialized graph of the ontology for exploration and path queries
Ontology agent (preview)	Copilot that answers natural-language questions over the ontology
Target ontology

Entity type	Inherits from	Data source
Location		IQ_Lakehouse > dimlocations
Store	Location	IQ_Lakehouse > dimlocations
Distribution Center	Location	IQ_Lakehouse > dimlocations
Product		IQ_Lakehouse > dimproducts
Frozen Product	Product	IQ_Lakehouse > dimproducts
Perishable Product	Product	IQ_Lakehouse > dimproducts
Inventory		IQ_Lakehouse > fact_inventory_positions
Supplier		IQ_Lakehouse > dimsuppliers
Shipment		IQ_Lakehouse > factshipments
Refrigeration Unit		IQ_Lakehouse > dim_refrigeration_units
Refrigeration Telemetry		TelemetryDataEH > RefrigerationTelemetry
Sale		SalesReport semantic model > Sales (created with the Ontology agent)
