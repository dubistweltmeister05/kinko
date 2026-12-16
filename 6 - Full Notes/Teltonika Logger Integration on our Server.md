[[Rhygen Server]]

We have a 3rd party logger, that publishes data over plain TCP. We are looking to integrate it into our server and dashboard, and I have thought of a way to do this cleanly. I need your input on how can this be executed. 

First up - this is how the logger publishes data - https://wiki.teltonika-gps.com/view/Codec

I am thinking of keeping a TCP socket open on a particular port of our server. I shall configure these loggers to establish a connection to the domain and configured port of the server. I'll have to write a new ingester and decoder for the traffic that we are logging from these loggers. That'll help me get the data stored into the S3 bucket of our server. The parquet files, and the piecing-together of the 10 minute chunks into a single file shall be constant.  

For the visualization of the data, I am thinking of having a new page on the dashboard. The existing one shall be named as MQTT-Logger, and the new one shall be called TCP-Logger. The new page shall have the new packet structure, and the rest shall stay the same as it already is. 

Can you take a look at this (as and when you can spare some time), and guide me through the planned implementation? 


DEVICE ID - 4A015DC6
PASSWORD - 
AWS_PROFILE=rhygen uv run provision --ssm-param /rhygen/secrets/device-key \
  add 4A015DC6 --name "CSN_Logger_1" --firmware vnext --site "Bench, office" \
  --out ~/login-1A2B3C4D.json

