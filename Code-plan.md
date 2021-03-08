# Week 2: Code plan

The design of my feature is all about getting someone's steamID and requesting specific data from the steamAPI. This is all needed to match people based on the games they play.  
![Codeplan](https://user-images.githubusercontent.com/26056259/109855678-dfe19000-7c58-11eb-8d32-03ebe32ac891.png)

### HTML
HTML is the blueprint of a website, in this case the HTML will structure form, input and text elements. 
On the second page, the user sees the results of them entering their steamID or logging in via steam. 
Within the HTML code, I will use templating with EJS to fetch profile information from the steamAPI.

### CSS 
The application has to be both functional on mobile and desktop, modern techniques focus on a mobile-first mindset where we build an application and code it in a specific way so that it's just as functional and good looking on desktop. CSS will do most of the centering of elements and make the forms and inputs look a lot better with custom borders/paddings/margins. 

### JS
Most of the Javascript will be back-end, however on the profile page I will use Javascript templating to display a user's profile information. 