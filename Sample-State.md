```js
{
    entities: {
	users: {
            1: {
                id: 1,
                username:"greenyogi",
            },
            2: {
                id: 2,
                username:"alice_in_wonderland"
            },
            3: {
                id: 3,
                username: "liz_in_texas"
            }
        },
	pins: {
            1: {
                id: 1,
                creatorId: 1,
                description: "Mediterranean turkey meatballs make for a perfect meal any night of the week",
                title: "Mediterranean Turkey Meatballs",
                link: "https://www.acedarspoon.com/mediterranean-baked-turkey-meatballs/",
                boardId: 1
            },
            2: {
                id: 2,
                creatorId: 2,
                description: "Easy and delicious recipe for homemade tzatziki",
                title: "The best homemade tzatziki",
                link: "https://selfproclaimedfoodie.com/tzatziki/",
                boardId: 1
            },
            3: {
                id: 3,
                creatorId: 1,
                description: "This easy recipe preps chicken thighs in a lemon-herb Greek marinade",
                title: "Greek Lemon Chicken",
                link: "https://downshiftology.com/recipes/greek-lemon-chicken/",
                boardId: 1
            }
        },
        boards: {
            1: {
                id: 1,
                creatorId: 1,
                description: "healthy, delicious, mediterranean inspired - all collected here",
                name: "Mediterranean inspired meals",
                private: false
            }
        },
        follows: {
            1: {
                id: 1,
                userId: 3,
                followedId: 1
            }
        }
    },
    session: {
	currentUser: 1
    },
    ui: {
	modalOpen: true
    },
    errors: {
	userErrors: [],
	sessionErrors: [],
	postErrors: []
    }
}
```