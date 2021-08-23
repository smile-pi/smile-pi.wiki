If you want to access Futon (couchdb admin) from the network when you're connected to SMILE pi

type in `ssh -L15984:127.0.0.1:5984 pi@192.168.12.1`

Then in a browser, while connected to the SMILE wifi, go to: `http://localhost:15984/_utils/`
 
#### NOTE THIS CURRENTLY ISN'T WORKING, BUT IT'S CLOSE!   

To delete all data (when making a fresh plug) open a console windows in Chrome and copy-paste the following code into the console:
```
var couchUrl = "";
$.getJSON("http://localhost:5984/smile/_design/usage/_view/all/", function(data) {
    data.rows.forEach(function (doc) {
	$.getJSON("http://localhost:5984/smile/"+doc.id, function(d) {
         $.ajax({
            url: 'http://localhost:5984/smile/' + d.id + '?rev=' + d.rev,
            type: 'DELETE',
            success: function(result) {
                console.log("Deleted document with id " + d.id);
            }
          });
        console.log(d);
	});
    });
});
```

Note: I did this on 6-17-18
https://github.com/ausmarton/couch-bulk-delete