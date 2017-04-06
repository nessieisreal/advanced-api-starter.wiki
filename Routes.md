Routes

Routes are the predefined URL paths your API responds to. 

    app.get('/', function(req, res) {
        res.send('Return WHATEVER YOU WANT');
    });

This specific route handles all GET Requests. The URL path can be changed to create a more specific route. 

For Example

    app.get('/flights/:id', function(req, res) {
        res.send('Return Information about a flight or something I don't know');
    });
 
