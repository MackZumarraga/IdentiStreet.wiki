```
{
    entities: {
        users: {
            1: {
                id: 1,
                name: "Jack Street",
                email: "jackstreet@gmail.com"
                phoneNumber: "5555555555"
            },
            2: {
                id: 2,
                name: "Jill Street",
                email: "jillstreet@gmail.com"
                phoneNumber: "4444444444"
            }
        },
        listings: {
            1: {
                id: 1,
                address: "555 ABC Street, New York NY 55555",
                neighborhood: "Upper West Side",
                category: "rental",
                price: 2400,
                bedrooms: 2,
                baths: 1,
                description: "This laid-back brownstone comes with a polished interior. Located in the heart of west village.",
                squareFeet: 360,
                dollarsPerSqFt: 133,
                brokerFee: true,
                outdoorSpace: true,
                dishwasher: true,
                washerDryerInUnit: true,
                washerDryerInBuilding: true,
                guarantoorsAccepted: true,
                furnished: true,
                fireplace: true,
                centralAir: true,
                cityView: true,
                parkView: true,
                skylineView: true,
                elevator: true,
                doorman: true,
                gym: true,
                garageParking: true,
                petsAllowed: true,
                swimmingPool: true,
                leasingLaunchDate: '10/25/2021',
                listingAgent: 'Sparta Associates'
            }
        },
        searches: {
            1: {
                id: 1,
                userId: 1,
                neighborhood: "Upper West Side",
                category: "rental",
                minPrice: 2000,
                maxPrice: 3000,
                bedrooms: 2,
                baths: 1,
                brokerFee: true,
                squareFeet: 360,
                outdoorSpace: true,
                dishwasher: true,
                washerDryerInUnit: true,
                washerDryerInBuilding: true,
                guarantoorsAccepted: true,
                furnished: true,
                fireplace: true,
                centralAir: true,
                cityView: true,
                parkView: true,
                skylineView: true,
                elevator: true,
                doorman: true,
                gym: true,
                garageParking: true,
                petsAllowed: true,
                swimmingPool: true,
                leasingLaunchDate: '10/25/2021',
                listingAgent: 'Sparta Associates'
            }
        },
        favorited_listings: {
            1: {
                id: 1,
                userId: 1,
                listingId: 2
            },
            2: {
                id: 2,
                userId: 2,
                listingId: 1
            }
        },
        ui: {
            loading: false,
            modal: "login/signup"
        },
        session: {
            currentUserId: 1;
        },
        errors: {
            login: ["Incorrect username or password"],
            signup: ["Cannot be have an empty username or must have at least 6 characters for password"],
            searchBar: ["Unknown entity"] //i.e. for searching listings via zipcode or address
        }
}
