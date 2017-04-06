# Now it's time to organize your routes so it's not a jumble of sadness. 


## First

Create a file in your root directory named `routes.js` This is where a list of your routes will live. Routing in this sense is essentially the URL address/parameters of your endpoint. 

Put this in it.

    module.exports = function(app){
        var zoo = require('./resources/zoo');
        app.get('/zoo', zoo.findAll);
    }

## Next

Create a folder in your root directory named `resources`

Create a file inside the `resources` folder named `zoo.js`

This is where your JSON objects will live. For now, we are going to hard code the JSON objects themselves. However, later, you will be pulling straight from a data store (MongoDB in this specific case).

    exports.findAll = function(req, res){
      res.send([{
        "id": 1,
        "name": "Panda",
        "description": "Hello my name is Panda"
      }, {
  	    "id": 2,
  	    "name": "West African gaboon viper",
  	    "description": "I honestly have no idea what this animal is"
      }]);
    };

