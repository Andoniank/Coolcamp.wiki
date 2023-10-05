```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "John",
                lastName: "Doe",
                zipcode: "84921",
                isHost: true,
                phoneNumber: "818-818-8181",
                bio: "located in Los Angeles, I enjoy long walks in the forest and camping in tents",
                address: "3452 E FOOTHILL BLVD STE 1140B PASADENA CA 91107-6035 USA",
                profilePicUrl: "https://i.imgur.com/example.jpg"
            }
        },
        campsites: {
            1: {
                id: 1,
                name: "Salmon Creek Ranch",
                location: "Bodega Bay, California",
                acres: 400,
                numberOfSubSites: 7,
                lodging: true,
                rv: true,
                tents: true,
                activities: ["biking", "boating", "fishing", "hiking", "horseback riding", "paddling", "climbing", "wildlife watching"],
                natural_features: ["beach", "forest", "redwoods", "costal", "farm", "ranch", "river, stream, or creek"],
                description: "Located within 45 minutes of the wine country and 2 miles from the coast, our property is 400 acres of rolling hills and redwood groves, with a creek running along its base. With miles of trails meandering through quiet woods and meadows, you will be able to revel in the tranquility of a private preserve, without sacrificing easy access to some of Sonoma County's most famous attractions.",
                hostId: 1
            }
        },
        subCampsites: {
            1: {
                id: 1,
                name: "Creekside Camp #2",
                type: "Tent site",
                maxGuests: 6,
                description: "Our Creekside Camp offers secluded tranquility on the banks of Salmon Creek, home of collaborative efforts to restore native Coho Salmon.",
                dailyRates: 250,
                amenities: ["campfires allowed", "toilet avaiable", "Pets allowed", "picnic table present", "no portable water", "no showers", "no wifi"],
                campsiteId: 1
            }
        },
        reservations: {
            1: {
                id: 1,
                startDate: "02-25-12",
                endDate: "02-27-12",
                userId: 2,
                subCampsiteId: 1,

            }
        },
        reviews: {
            1: {
                id: 1,
                recommend: true,
                description: "lovely campsite near a river. Just wish it had wifi",
                userId: 2,
                subCampsiteId: 1
            }
        },
        favorites: {
            1: {
                id: 1,
                userId: 2,
                campsiteId: 1,
            }
        }    
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username or password"],
        signUp: ["email cannot be blank", "first name cannot be blank", "last name cannot be blank", "zipcode cannot be blank"],
        reviews: ["must choose a recommendation", "description cannot be left blank"]
    },
    session: { currentUserId: 3 }
}
```