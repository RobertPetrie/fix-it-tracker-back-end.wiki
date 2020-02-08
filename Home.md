# Fix-IT Tracker Entity Relationship Diagram

![component-diagram](http://www.plantuml.com/plantuml/png/dL9DImCn4BtdLuGz5dhm7nG4mMlnliHagi5yXCn4AE9_DxFfRgoxelIIpBptvhrqkWSabQbu9xHJYFA-84KF6J-4bDRK8oWFzLB6P42iLOfrneqw6iQrfJE3ERxRe45yYelJ4PAottoC8XXZWW1BfwDF3cW2z2LujAPxF1Buxe2GhNBSLNYaSuAL-Ac2gwVxQC3nhK8vAKqbG_xvpZc9v_A4i7TBuc9wRoDWRl7LfiGTPQNVR7WPG_7FszuFgZZYWCLzTfOdfhZS63i2HbV8nh0zcnV-oc1AM-t10Efi4wkxj2VyfLy-3JdS3NAttyjXDyn_ivYtVyqoYg9fjkOQp-VlRFin36_GZHGTk5suNhdezN_K1mYcUFS5)

[*editable version*](http://www.plantuml.com/plantuml/uml/dL9DImCn4BtdLuGz5dhm7nG4mMlnliHagi5yXCn4AE9_DxFfRgoxelIIpBptvhrqkWSabQbu9xHJYFA-84KF6J-4bDRK8oWFzLB6P42iLOfrneqw6iQrfJE3ERxRe45yYelJ4PAottoC8XXZWW1BfwDF3cW2z2LujAPxF1Buxe2GhNBSLNYaSuAL-Ac2gwVxQC3nhK8vAKqbG_xvpZc9v_A4i7TBuc9wRoDWRl7LfiGTPQNVR7WPG_7FszuFgZZYWCLzTfOdfhZS63i2HbV8nh0zcnV-oc1AM-t10Efi4wkxj2VyfLy-3JdS3NAttyjXDyn_ivYtVyqoYg9fjkOQp-VlRFin36_GZHGTk5suNhdezN_K1mYcUFS5)

# Rebuild the Database
If you need to rebuild the database follow these steps:
1. First open **SQL Server Object Explorer** and locate the entry for your database.
2. Right-click and select **Delete**
3. When the **Delete Database** dialog appears check off **Delete backup and restore history information for databases** and **Close existing connections** then select **OK**
4. Then in the .NET Core CLI run this command to build the database: `dotnet ef database update`
5. Then run this command to run the application and populate the database: `dotnet watch run`

