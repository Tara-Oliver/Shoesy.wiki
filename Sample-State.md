 ```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'Gema',
                email: 'gmama88@gmail.com' 
                },
                2: {
                    id: 2,
                    username: 'Lisa',
                    email: 'leelee1776@gmail.com' 
                    }
                },
        product: {
            1: {
                id: 1,
                name: `Handmade Genuine Leather Women's Thong Sandals`,
                price: 99.00,
                category: 'flat sandals',
                description: `Handmade Genuine Leather Women's Thong Sandals, one of the iconic sandals, show a strong stance by combining with genuine leather quality. One of the most popular strap sandal models of the new season, these women's shoes will be the signature of your style in your daily, office and special days. It is waiting to meet you with white, brown and black color options`,
                seller_id: 2
                },
            2: {
                id: 2,
                name: `Huarache Sandal ~ All Sizes Boho- Hippie Vintage`,
                price: 49.00,
                category: 'flat shoes',
                description: `This style is Beige with Black color

                Made in Mexico
                Handmade
                100% Natural Leather
                Completely handmade
                A unique style Huarache.`,
                seller_id: 3
                }
                  },
        reviews: {},
        cart: {},
        cart_item: {}
                },

    session: {
        currentUser: 1
    },
    errors: {
            session: ["Password was incorrect.", "Username is invalid.", "Email address is invalid."],
                    cart: ["Your cart is empty."]
}
    };