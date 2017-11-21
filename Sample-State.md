# Sample State

```javascript
{
  entities: {
    workouts: {
      1: {
        id: 1,
        title: "Hawk hill on a sunny morning",
        description: "Riding the Tarmac with new brake pads.",
        duration: "2:25:49",
        speed: 15.1,
        user_id: 11,
        route_id: 1,
        created_at: "Fri, 10 November 2017 12:16:08"
      },
      2: {
        id: 2,
        title: "Muir wood hike",
        description: "A chilly overcast day, but still worth it!",
        duration: "4:13:20",
        speed: 1.8,
        user_id: 23,
        route_id: 2,
        created_at: "Wed, 1 November 2017 09:39:47"
      },
      3: {
        id: 3,
        title: "Runnin sesh",
        description: "Hit some mad PR's",
        duration: "1:30:00",
        speed: 5.8,
        user_id: 25,
        route_id: 3,
        created_at: "Fri, 24 November 2017 14:56:12"
      }
    },
    routes: {
      1: {
        id: 1,
        title: "Home to Marin headlands",
        start_point: "37.708729, -122.452868",
        end_point: "37.831325, -122.523382",
        type: "ride",
        user_id: 11,
        distance: 36.7,
        elevation: 2011
      },
      2: {
        id: 2,
        title: "Loop through the woods",
        start_point: "37.891267, -122.569239",
        end_point: "37.901708, -122.602422",
        type: "run",
        user_id: 23,
        distance: 7.6,
        elevation: 430
      },
      3: {
        id: 3,
        title: "Tracks to highway",
        start_point: "34.038200, -118.377271",
        end_point: "34.018223, -118.492871",
        type: "run"
        user_id: 25,
        distance: 8.7,
        elevation: 279
      }
    },
  },  
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username or password"],
    workoutForm: ["Workout title cannot be blank"],
    routeForm: ["Route title cannot be blank"],
  },
  session: {
    id: 57,
    username: "PeteFromSF",
    email: "psmith78@gmail.com"
  }
}

```