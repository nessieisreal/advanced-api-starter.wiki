    exports.findAll = function(req, res){
      Animal.find({},function(err, results) {
        return res.send(results);
      });
    };