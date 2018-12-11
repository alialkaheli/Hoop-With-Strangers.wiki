```js
{
  entities: {
        users: {
              1: { 
                    id: 1, 
                    fName: "Martin", 
                    email: "Martin@gmail.com", 
                    cityName: "San Francisco"
                  },
              2: { 
                    id: 2, 
                    fName: "Rosa", 
                    email: "Rosa@gmail.com", 
                    cityName: "New York"
                  },
              3: { 
                    id: 3, 
                    fName: "Alex", 
                    email: "Alex@gmail.com", 
                    cityName: "San Francisco"
                  },
              4: { 
                    id: 4, 
                    fName: "Sandra", 
                    email: "Sandra@gmail.com", 
                    cityName: "New York"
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
                    time: "12:30", 
                    address: "399 West Broadway", 
                    userId: 2, 
                    cityId: 2
                  },
                2: { 
                    id: 2, 
                    date: "Sat Dec 8", 
                    time: "5:30", 
                    address: "699 Delancey St", 
                    userId: 3, 
                    cityId: 1
                  }
              },
          reservations: {
                  1: { 
                    id: 1, 
                    eventId: 1, 
                    groupId: [2,4]
                  },
                  2: { 
                    id: 2,
                    eventId: 2, 
                    groupId: [1,3]
                  },
              }
          },
	    errors: {
		      userErrors: ["following parameters are either taken or not inputed: first name, email, city, or password"],
		      eventError: [" the following parameters are not filled in"]
	    }
}
```