Fixtures are sample data loaded into the database for testing or developpement purpose. To generate fixtures in the database, run this in the commandline:

```bash
node cli/fixtures.js
```

In `flux2-server`, fixtures are generated from `api/models` files. To specify thoses fixtures, there is a attribut `fixtures` in each models. This attribut contain an `Object` with two different type of elements. Keys of this object will be used to print if a creation is successful or not.


```javascript
fixtures: {
    // You can put directly attributes of the fixture elements
    bar1: {
        name: 'Bar ' + faker.fake("{{name.lastName}}"),
        group: 'bar',
        location: 'Chapiteau',
        role: 'bar',
    },
    bar2: {
        name: 'Bar UNG',
        group: 'bar',
        location: 'Hall N',
        role: 'bar',
    },
    // Or you can put async functions that will generate array of thoses attributes
    etuuttUserPerTeam: function(callback) {
        Team.find().exec((error, teams) => {
            if(error) {
                callback(error);
            }
            let result = {};
            for (team of teams) {
                result['PC ' + team.name] = {
                    login: faker.random.alphanumeric(8),
                    ip: null,
                    name: faker.fake("{{name.firstName}} {{name.lastName}}"),
                    phone: faker.phone.phoneNumber(),
                    team: team.id,
                }
            }
            return callback(null, result);
        });
    },
},
```

Some fixtures have to be executed in a specific order because of foreign keys. To configure the order, edit `config/fixtures.js`.