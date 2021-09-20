```js
{
  entities: {
    users: {
        5: {
            id: 5,
            email: 'HireMe@gmail.com',
            reviewIds: [8, 3, 11, 54, 17]
        }
    },
    },
    businesses: {
            27: {
                id: 27,
                businessName: 'Cheeseboard',
                rating: 5,
                type: 'pizza',
                address: '8592 Olive Garden Ave',
                hours: '10AM - 9PM',
                description: 'A pizzeria, bakery & cheese shop, this spot serves 1 style of veggie pizza per day & limited seats.'
            },
            3: {
                id: 3,
                businessName: 'King Pin Donuts',
                rating: 3,
                type: 'bakery',
                address: '2521 Durant Ave A, Berkeley, CA 94704',
                hours: '7AM - 3AM',
                description: 'Long-running (since 1939) outpost offering fresh-baked donuts until the wee hours daily.'
            },
            18: {
                id: 18,
                businessName: 'Cafe Blue Door',
                rating: 4,
                type: 'cafe',
                address: '2244 Bancroft Way, Berkeley, 94704',
                hours: '9AM - 4PM',
                description: 'Small college cafe ffering Bagels, Breakfast, Coffee and Tea, Dinner, Lunch Specials, Salads, Sandwiches, Smoothies and Juices.'
            }
        },
        reviews: {
            17: {
                id: 17,
                rating: 4,
                content: 'Great portions and low prices!',
                userId: 83,
                businessId: 27
            },
            42: {
                id: 42,
                rating: 2,
                content: 'I would rather eat my own cooking.',
                userId: 5,
                businessId: 27
            },
            37: {
                id: 27,
                rating: 5,
                content: 'By far the best pizza outside of NYC!',
                userId: 2,
                businessId: 27
            }
        },
    session: {
        currentUser: 5
    },
    ui: {
		modalOpen: true
	},
    errors: {
        userErrors: ["Could not find a result."],
		    sessionErrors: ["Invalid username or password."],
		    postErrors: ["Reviews must be at least 100 characters."]
    }
```