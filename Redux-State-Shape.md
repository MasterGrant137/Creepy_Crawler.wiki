# Redux State Shape

### Store
```
session: {
    user: {
        email: string,
        id: integer,
        username: string
        created_at: timestamp,
        updated_at: timestamp,
    }
}

theme: {
    "1": {
        id: integer,
        user_id: integer,
        active: boolean,
        background_color: string,
        background_image: string,
        font_color: string,
        font_family: string,
        font_size: integer,
    }
    ...
    "5": {
        id: integer,
        user_id: integer,
        active: boolean,
        background_color: string,
        background_image: string,
        font_color: string,
        font_family: string,
        font_size: integer,
    }
}

history: {
      "1": {
          id: integer,
          user_id: integer,
          search: string,
          visit: string,
          created_at: timestamp,
          updated_at: timestamp,
       }
       ...
      "∞": {
          id: integer,
          user_id: integer,
          search: string,
          visit: string,
          created_at: timestamp,
          updated_at: timestamp,
      }
}
```

### React Data Flow
![React Data Flow](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/images/react_data_flow.jpg)
