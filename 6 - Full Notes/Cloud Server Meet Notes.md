[[Rhygen Server]]

AWS Alternates - Railway or some other Euro brand. Don't, it's not the best move to move over,

till 10, stay on Micro. Scale if needed. RAM is the biggest issue. 

Clickhouse DB instead of the normal SQLite DB. Better for ML Jobs and the App Database.  Too much costing at the moment. 

The DB shall be a private subnet. Broker on Public Subnet. 

Dual copy on the Server, with S3 buckets. KMS and secrets manager for safety setups. 

Dash shall be basic for now, and can be scaled up. 
- Can even use redis, have a simple database that is shown on the Dash.


