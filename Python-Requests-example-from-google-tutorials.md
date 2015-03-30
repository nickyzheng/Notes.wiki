```python
import requests

with requests.Session() as c:
	url = 'http://www.noobmovies.com/accounts/login/?next=/'
	USERNAME = 'n1cky'
	PASSWORD = '111111'
	c.get(url)
        csrftoken = c.cookies['csrftoken']
	login_data = dict(csrfmiddlewaretoken = csrftoken, username = USERNAME, password = PASSWORD, next = '/')
	c.post(url, data = login_data, headers = {"Referer": "http://www.noobmovies.com/"})
	page = c.get('http://www.noobmovies.com')
	print page.content
```