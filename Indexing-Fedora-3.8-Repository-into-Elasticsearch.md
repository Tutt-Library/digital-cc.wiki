## Manual Indexing
1. Open a Python shell and paste in the following `indexer_setup` Python function, be sure to change the path variable "C:\\\\digitalcc-ui" to the location of this project.
<pre>
def indexer_setup():
	global sys, es, indexer
	import sys
	sys.path.append("C:\\\\digitalcc-ui")
	import search.indexer
	indexer = search.indexer.Indexer()
	es = search.REPO_SEARCH
</pre>
1.  Run `indexer_setup` from you Python shell on an empty Elasticsearch index:
<pre>
>>> indexer_setup()
Elastic search repository index exists False
</pre>
1.  To index the entire repository, point to the root pid, in CC's case, it is `coccc:root`. You can also indexed smaller collections by passing in the pid. Running this function will display a status as it recursively travels all of the collection's child objects.
<pre>
>>> indexer.index_collection("coccc:root")
Started indexing collection coccc:root at 2016-02-17T22:11:08.018396
.
.
.
Indexing done coccc:root at 2016-02-17T22:39:26.152896, total object 11 total time 28.3
</pre>
