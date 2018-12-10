```js
{
  entities: {
        users: {
              1: { 
                    id: 1, 
                    fname: "Martin", 
                    email: "Martin@gmail.com", 
                    city_name: "San Francisco"
                  },
              2: { 
                    id: 2, 
                    fname: "Rosa", 
                    email: "Rosa@gmail.com", 
                    city_name: "New York"
                  },
              3: { 
                    id: 3, 
                    fname: "Alex", 
                    email: "Alex@gmail.com", 
                    city_name: "San Francisco"
                  },
              4: { 
                    id: 4, 
                    fname: "Sandra", 
                    email: "Sandra@gmail.com", 
                    city_name: "New York"
                  }
              },
        cities: {
                1: { 
                    id: 1, 
                    name: "San Francisco"},
                2: { 
                    id: 2,
                    name: "New York"
                  }
              },
        events: {
                1: { 
                    id: 1, 
                    date: "Fri, Dec 7", 
                    time: 12:30, 
                    address: "399 West Broadway", 
                    user_id: 2, 
                    city_id: 2
                  },
                2: { 
                    id: 2, 
                    date: "Sat Dec 8", 
                    time: 5:30, 
                    address: "699 Delancey St", 
                    user_id: 3, 
                    city_id: 1
                  }
              },
          reservations: {
                  1: { 
                    id: 1, 
                    event_id: 1, 
                    group_id: [2,4]
                  },
                  2: { 
                    id: 2,
                    event_id: 2, 
                    group_id: [1,3]
                  },
              }
          },
	    errors: {
		      userErrors: ["following parameters are either taken or not inputed: first name, email,city, or password"],
		      eventError: [" the following parameters are not filled in"]
	    }
}
```