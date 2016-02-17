## Steps for Repairing MODS Metadata
1. Open a Python shell, import Elasticsearch, and create an ES instance with the search index location 
(here we're using *li-testdocker1*):
<pre>
>>> from elasticsearch import Elasticsearch
>>> digital_cc_es = Elasticsearch(['li-testdocker1'])
</pre>
1. Next, construct a filter DSL to retrieve all of the pids that you want changed. Make sure that the size is large enough to grab all of the Fedora Objects that match your query. (Here we're searching for all Geographic Subjects that have the string *Colorado Springs, Colo.*):
<pre>
filter_dsl = {
	"size": 100,
	"fields": ["pid", "titlePrincipal"],
	"query": {
		"term": {
			"subject.geographic": "Colorado Springs, Colo."
			}
		}
	}
</pre>
1. Save the results from running the query, create a list for all the PIDS, and then iterate through the result hits, extract the pid and then append it your pid list:
<pre>
>>> result = digital_cc_es.search(body=filter_dsl, index='repository')
>>> pid_list = []
>>> for hit in result.get('hits').get('hits'):
        pid = hit.get('fields').get('pid')[0]
        pid_list.append(pid)
</pre>
1. Create an Xpath expression that matches the MODS element you want to change. Since the repair.mods module using the ElementTree XML module, you're better off creating a MODS namespace first and then constructing your using the MODS
namespace:
<pre>
>>> from rdflib import Namespace
>>> MODS = Namespace("http://www.loc.gov/mods/v3")
>>> geo_subject_xpath = "{{{0}}}subject/{{{0}}}geographic".format(MODS)
</pre>
1. Run the convenience function `repair_setup` replace the sys.path "C:\\digitalcc-ui" with the file-path to the Digital-cc project location on your workstation:
<pre>
def repair_setup():
	global mods
	import sys, rdflib
	sys.path.append("C:\\digitalcc-ui")
	import repair.mods as mods
>>> repair_setup()
</pre>
1. Final step is to call the `mods.update_multiple` function with your `pid_list`, xpath, old value, and new value. In this example we are replacing *Colorado Springs, Colo.* with *Colorado Springs, (Colo.)*:
<pre>
>>> mods.update_multiple(
        pid_list,
        geo_subject_path,
        "Colorado Springs, Colo.",
        "Colorado Springs, (Colo.)")
