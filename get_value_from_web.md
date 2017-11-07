import urllib2

url = 'http://finans.mynet.com/borsa/hisseler/asels-aselsan/'
while 1:
    request = urllib2.Request(url)
    handle  = urllib2.urlopen(request)
    content = handle.read()
    splitted_page = content.split('<div class="fnEnCol-1">',1)
    splitted_page = splitted_page[1].split('</span>')
    value = splitted_page[0].split('<span>',1)
    print value[1]
