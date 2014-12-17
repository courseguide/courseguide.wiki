This will change the graph from pie -> column  
The problem here was that the params column is json(dict) string and we needed to update only the "type_graph"'s value  

`UPDATE feed_modules SET params = REPLACE( params, '\"type_graph\":\"pie\"', '\"type_graph\":\"column\"' ) WHERE id >=1025`