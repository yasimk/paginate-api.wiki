The code allows you to read large JSON files that has multiple pages on it.
Based on the "next" value, the Python code will navigate through all the pages. 
###
``Sample JSON``
``{``
    ``"count": 9079,``
    ``"next": "https://abc.net/app/compass/job?issued=all&page=1&process=process1",``
    ``"results": [``
        ``{``
           ``"key1":"value1",``
           ``"key2":"value2",``
           ``"key3":"value3"``
        ``},``
        ``{``
           ``"key1":"value1",``
           ``"key2":"value2",``
           ``"key3":"value3"``
        ``},``
        ``{``
           ``"key1":"value1",``
           ``"key2":"value2",``
           ``"key3":"value3"``
        ``}``
    ``]``