```
{
    entities: {
        users: {
            1: {
                id: 1,
                name: "Jack Street",
                email: "jackstreet@gmail.com"
                phone_number: "5555555555"
            },
            2: {
                id: 2,
                name: "Jill Street",
                email: "jillstreet@gmail.com"
                phone_number: "5555555555"
            }
        },
        listings: {
            1: {
                id: 1,
                address: "555 ABC Street, New York NY 55555",
                location: "Manhattan",
                category: "rental",
                price: 2400,
                bedrooms: 2,
                baths: 1,
                description: "This laid-back brownstone comes with a polished interior. Located in the heart of west village.",
                square_feet: 360,
                dollars_per_sq_ft: 133,
                park_view: true,
                gym: true,
            },
            2: {
                id: 2,
                address: "444 ZYX Street, New York NY 44444",
                location: "Brooklyn",
                category: "rental",
                price: 1500,
                bedrooms: 1,
                baths: 1,
                description: "Fully furnished and located in East Williamsburg!",
                square_feet: 200,
                dollars_per_sq_ft: 68,
                pets_allowed: true,
                furnished: true
            }
        },
        searches: {
            1: {
                id: 1,
                user_id: 1,
                location: "Manhattan",
                category: "rental",
                min_price: 2000,
                max_price: 3000,
                bedrooms: 2,
                baths: 1,
                park_view: true,
                gym: true
            },
            2: {
                id: 2,
                user_id: 2,
                location: "Brooklyn",
                category: "rental",
                min_price: 1000,
                max_price: 2000,
                bedrooms: 1,
                baths: 1,
                pets_allowed: true,
                furnished: true
            }
        },
        favorited_listings: {
            1: {
                id: 1,
                user_id: 1,
                listing_id: 2
            },
            2: {
                id: 2,
                user_id: 2,
                listing_id: 1
            }
        },
        tracked_searches: {
            1: {
                id: 1,
                user_id: 1,
                search_id: 2
            },
            2: {
                id: 2,
                user_id: 2,
                search_id: 1
            }
        },
        session: {
            currentUserId: 1;
        }
}
