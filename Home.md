認証付きProoxy環境で、ElasticSearch、FESSのインストール

java -version

wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.5.4.tar.gz

tar xfvz elasticsearch-6.5.4.tar.gz

cd elasticsearch-6.5.4

sudo ES_JAVA_OPTS="-Dhttps.proxyHost=HOST -Dhttps.proxyPort=PORT -Dhttps.proxyUser=ID -Dhttps.proxyPassword=PW -Dhttp.proxyHost=HOST -Dhttp.proxyPort=PORT -Dhttp.proxyUser=ID -Dhttp.proxyPassword=PW -Djdk.http.auth.tunneling.disabledSchemes=\"\" -Djdk.http.auth.proxying.disabledSchemes=\"\" " ./bin/elasticsearch-plugin install analysis-kuromoji
はダメだった。

wget https://artifacts.elastic.co/downloads/elasticsearch-plugins/analysis-kuromoji/analysis-kuromoji-6.5.4.zip
sudo ./bin/elasticsearch-plugin install file:///home/chemoinfo/elasticsearch-6.5.4/analysis-kuromoji-6.5.4.zip


* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-analysis-fess/6.5.0/elasticsearch-analysis-fess-6.5.0.zip
* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-analysis-extension/6.5.0/elasticsearch-analysis-extension-6.5.0.zip
* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-configsync/6.5.0/elasticsearch-configsync-6.5.0.zip
* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-dataformat/6.5.0/elasticsearch-dataformat-6.5.0.zip
* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-langfield/6.5.0/elasticsearch-langfield-6.5.0.zip
* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-minhash/6.5.0/elasticsearch-minhash-6.5.0.zip
* wget http://central.maven.org/maven2/org/codelibs/elasticsearch-learning-to-rank/6.5.0/elasticsearch-learning-to-rank-6.5.0.zip


sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-analysis-fess-6.5.0.zip
sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-analysis-extension-6.5.0.zip
sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-configsync-6.5.0.zip
sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-dataformat-6.5.0.zip
sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-langfield-6.5.0.zip
sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-minhash-6.5.0.zip
sudo ./bin/elasticsearch-plugin install --batch file:///home/chemoinfo/elasticsearch-6.5.4/elasticsearch-learning-to-rank-6.5.0.zip

