# Sample State

```javascript
{
  entities: {
    workouts: {
      1: {
        id: 1,
        body: "Hawk hill on a sunny morning",
        user_id: 11,
        distance: 12.5,
        speed: 15.1,
        elevation: 1736
      },
      2: {
        id: 2,
        body: "Muir wood hike",
        user_id: 25,
        distance: 5.6,
        speed: 1.8,
        elevation: 876
      },
      3: {
        id: 3,
        body: "Runnin sesh",
        user_id: 25,
        distance: 5.6,
        speed: 1.8,
        elevation: 876
      }
    },
    routes: {
      1: {
        id: 1,
        body: "Santa Barbara hills",
        user_id: 11,
        distance: 36.7
        elevation: 2011
      },
      2: {
        id: 2,
        body: "NYC west side",
        user_id: 25,
        distance: 7.6
        elevation: 176
      },
      3: {
        id: 3,
        body: "Tracks to highway",
        user_id: 25,
        distance: 24.7
        elevation: 279
      }
    },
    users: {
      11: {
        id: 11,
        username: "PeteFromSF",
        email: "psmith78@gmail.com"
      }
      23: {
        id: 23,
        username: "AlabamaMan",
        email: "rolltide85@outlook.com"
      },
      25: {
        id: 25,
        username: "RollinNRidin",
        email: "rollinnridin@yahoo.com"
      }
    }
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