認証付きProoxy環境で、ElasticSearch、FESSのインストール

java -version

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.5.4.tar.gz

tar xfvz elasticsearch-6.5.4.tar.gz

cd elasticsearch-6.5.4

sudo ES_JAVA_OPTS="-Dhttps.proxyHost=HOST -Dhttps.proxyPort=PORT -Dhttps.proxyUser=ID -Dhttps.proxyPassword=PW -Dhttp.proxyHost=HOST -Dhttp.proxyPort=PORT -Dhttp.proxyUser=ID -Dhttp.proxyPassword=PW -Djdk.http.auth.tunneling.disabledSchemes=\"\" -Djdk.http.auth.proxying.disabledSchemes=\"\" " ./bin/elasticsearch-plugin install analysis-kuromoji
はダメだった。



