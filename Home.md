# Entity Relationship Diagram
![entity relationship diagram](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/app_images/erd.jpg)

---
# React Data Flow
+ **Backend** `database`
    + Flask route returns response from database
+ ↑↓ 
    + *WTForms intercepts and validates request for backend routes*
+ ↑
    + Redux store thunk requests from database
+ **Middle Tier** `middleware`
    + Redux store thunk → action creator → reducer → Redux store
+ ↓ 
    + *React hook useSelector() pulls data from Redux store for view code*
+ ↓↑
    + input → event handler → Redux store thunk
+ **Frontend** `view`
---
# Redux State Shape
```
{
  session: {
    user: {
      active_theme: null,
      clock_24: false,
      email: 'jseed@aa.io',
      id: 1,
      profile_media: 'https://randomuser.me/api/portraits/lego/8.jpg',
      theme_count: 1,
      username: 'Johnny Appleseed'
    }
  },
  history: {
    '0': {
      id: 506,
      search: 'neeeew state',
      tz: 'Pacific Standard Time',
      tz_abbrev: 'PST',
      updated_at: 'Sat, 13 Nov 2021 11:52:42 GMT',
      user_id: 1,
      visit: null
    },
  searchResults: {
    '0': [
      'https://www.bbc.co.uk',
      'The iconic movie quotes everybody gets wrong'
    ],
  },
  settings: {
    '1': {
      accent_1: '#d8c3a5',
      accent_2: '#8e8d8a',
      accent_3: '#e98074',
      background_color: '#eae7dc',
      background_media: '',
      background_rotate: false,
      font_color: '#e85a4f',
      font_family: 'Georgia, serif',
      font_size: '16px',
      id: 1,
      theme_name: '',
      user_id: 1
    }
  }
}
```
---
# Color Palette
![color_palette](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/app_images/color_palette.png)

```css
/* off-shade white */
color: #eae7dc;
background-color: #eae7dc;

/* khaki */
color: #d8c3a5;
background-color: #d8c3a5;

/* gray */
color: #8e8d8a;
background-color: #8e8d8a;

/* reddish-pink */
color: #e98074;
background-color: #e98074;

/* red */
color: #e85a4f;
background-color: #e85a4f;
```

```css
font-family: Georgia, serif;
font-size: 16px;
```
---
# Wireframe
![wireframe](https://github.com/MasterGrant137/Creepy_Crawler/blob/main/z-files/images/wireframes/wireframe_1.jpg)