####lib/http_util.py

This file holds all of the networking code. It uses the python requests library to make most of its requests, but has a bit of urllib and httplib. Each of the functions that send a request has a signal handler setup such that a signal alarm for the `timeout` variable. If the request takes longer than the timeout, the handler will raise an exception. If the request completes before the timeout, it will unset the alarm.

The use of the HTTPConnection in `upload_file()` is due to the preexisting code for making the multipart file. The multipart probably can be made with the requests, but I knew the `lib/makemulipart.py` file worked.