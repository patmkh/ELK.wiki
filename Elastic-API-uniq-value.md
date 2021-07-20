curl --insecure --user elasticx:xxxx -POST --header 'Content-Type: application/json' https://192.168.56.205:9200/winl
ogbeat-7.11.2-2021.07.15-000004/_search -d ' {   "from" : 0, "size" : 10000,
        "query": {
         "bool": {
              "must": [
                  {"match": {"event.code" : "3"}},
                 {"match": {"source.ip" : "192.168.56.1"}},
                 {"range": {"@timestamp":{"gt": "now-1h"}}}
           ]
          }
  },
   "_source": ["source.ip"]
  }' >> t1 &&
sleep 10
jq '.hits.hits | .[] | ._source.source.ip' t1 >> t2
sed -i 's/\"//g' t2
cat t2 | uniq >> t3
diff t3 t4 | grep '>' | sed -e 's/> //g' > t5
rm t1 t2 t3 t4