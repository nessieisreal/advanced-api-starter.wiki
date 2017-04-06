Generally, we want to define a "model" that your data adheres to.

## First
create a folder named `models` in your root directory

## Next

Create a file named `animals.js` 

This file is going to hold the specifications for what makes up an animal. Since we are simple people and this is a simple zoo. Our schema is going to look like this.

    var mongoose = require('mongoose'),
    Schema = mongoose.Schema;

    var AnimalSchema = new Schema({
      name: String,
      description: String
    });

    mongoose.model('Animal', AnimalSchema);


All this does is define an Animal Schema with two attributes `name` and `description`
