

1. Ingested batch data, telemetry data and report into the lakehouse 

<img width="911" height="387" alt="image" src="https://github.com/user-attachments/assets/6dd94ff3-7232-42ca-a2ed-f2058114d0a6" />


4. Create entity types and data bindings
First, create entity types. Entity types represent types of objects in a business. This step has three entity types: Store, Products, and SaleEvent. After you create the entity types, create their properties by binding source data columns in the IQ_Lakehouse lakehouse tables.

<img width="1300" height="772" alt="image" src="https://github.com/user-attachments/assets/7c7a9cfb-446d-4897-8183-bcd53c843c55" />

5. Observe the sections of the configuration page:
Entity type key: Identifies the field (or fields) that can be used to uniquely identify each record of ingested data.

Binding selection: Identifies the source table that holds the data for the binding.

Entity type key mapping: Identifies the column(s) in the source data table that map to the entity type key property. You can select string and integer columns from your source data as the entity type key. Together, the columns you select uniquely identify a record.

Properties: Lists the columns from the source data that will be represented as properties on the Store entity type. The Source column side populates automatically with the columns from the dimstore table, and the Property name side lists their corresponding property names on the Store entity type within ontology. For this tutorial, keep the default property names.

6. You see the Configure page of the entity type details. This page surfaces important information about the entity type, including its properties and data bindings. 

<img width="1152" height="825" alt="image" src="https://github.com/user-attachments/assets/38889ac2-e047-4667-9d03-106b71c9a917" />

Created for Store, Products and sales event 

<img width="1156" height="736" alt="image" src="https://github.com/user-attachments/assets/68fd03b5-0be4-4e46-9235-b3d75a128f71" />

7. create relationship types between the entity types to represent contextual connections in your data.

<img width="1150" height="693" alt="image" src="https://github.com/user-attachments/assets/5f03c0d1-43ac-49f1-846c-c59eec34c15b" />

<img width="1149" height="712" alt="image" src="https://github.com/user-attachments/assets/58d0052d-5b1a-464e-9b54-44ad05c32816" />


<img width="1157" height="891" alt="image" src="https://github.com/user-attachments/assets/fb8c2a0c-953a-4faa-a9a3-4af0c33ec47e" />


8. Configure the relationship

<img width="1079" height="888" alt="image" src="https://github.com/user-attachments/assets/eea9e014-9504-4ad9-8d8f-e21c0ee1ddf3" />

9. Relationship is created 


<img width="1094" height="908" alt="image" src="https://github.com/user-attachments/assets/1378916d-f9a5-4673-b457-29abe7ab00df" />

10. Similarly create another relationship 'sold' from Salesevent to Product

<img width="1091" height="942" alt="image" src="https://github.com/user-attachments/assets/e4df2aa4-e659-4ed3-bf21-c1fb7d12f8b1" />

11. 

<img width="1409" height="719" alt="image" src="https://github.com/user-attachments/assets/3850d853-a0a1-452d-8b9e-ef5af492e0f6" />

12. Enriching the ontology 

Enriched the ontology using the telemetry data. This entity type adds more domain context and introduces properties for time series data, which reflects live operational information.

 Note

For both static and time series data, you can create properties without binding data and bind data later, or create properties and bind data to them in a single step. 


<img width="1249" height="860" alt="image" src="https://github.com/user-attachments/assets/f72517a7-e976-45ca-9242-ace942ff0b8f" />

The properties are added to the Configure page, unbound to any data source.

12.2 Bind static data to properties. 

<img width="1300" height="801" alt="image" src="https://github.com/user-attachments/assets/c7811ffb-ed25-42a4-b2f5-87aa9a71cf51" />

12.3 Bind timeseries data to additional properties 

<img width="1150" height="828" alt="image" src="https://github.com/user-attachments/assets/90041012-2afd-4bdc-9227-40de7e8034bf" />

12.4 Add relationship type 

<img width="1162" height="830" alt="image" src="https://github.com/user-attachments/assets/607633bc-c143-4a08-a7a6-82cdaa11c76f" />


13. Add Metadata and business rules 

<img width="830" height="294" alt="image" src="https://github.com/user-attachments/assets/9ed94c7c-28c5-432d-ba99-e1df85db574e" />

14. Add Entity Metadata

<img width="1102" height="799" alt="image" src="https://github.com/user-attachments/assets/fe90766f-1276-46c7-b36b-620796c34a99" />


15. Creating ontology

<img width="1126" height="798" alt="image" src="https://github.com/user-attachments/assets/d5fa8378-3f17-4577-94be-638167a44914" />








