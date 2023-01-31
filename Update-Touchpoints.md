## Intro

This page guides you on how to update our in-app Touchpoints form.

<img width="1282" alt="Screen Shot 2022-12-15 at 16 47 04" src="https://user-images.githubusercontent.com/20211771/207983248-a9f176fc-e4d6-41e5-b5ff-e9972a9403df.png">

## Prerequisites
1. Must have a CDC PIV
2. Sign up for [Touchpoints](https://touchpoints.app.cloud.gov/admin) with a Login.gov account
3. Be added to the SimpleReport group for Touchpoints (ask Emma)

## Steps
### Edit Touchpoints forms
1. Once the prerequisites have been met, you should be able to see all the [the forms](https://touchpoints.app.cloud.gov/admin/forms).
<img width="443" alt="Screen Shot 2022-12-15 at 16 51 27" src="https://user-images.githubusercontent.com/20211771/207983974-ae89daca-24f1-470f-b85f-b939a01bcafa.png">

2. You can edit the form in the "Questions" tab
<img width="910" alt="Screen Shot 2022-12-15 at 16 53 40" src="https://user-images.githubusercontent.com/20211771/207984154-96db13d5-6dcb-4300-bb1a-9feab135d93a.png">

3. You can set the URLs for where the form accepts responses from in the "Delivery" tab
<img width="894" alt="Screen Shot 2022-12-15 at 16 53 57" src="https://user-images.githubusercontent.com/20211771/207984297-af893c70-3229-481e-97ce-a0196a8c61e1.png">


### Update the contents of the same Touchpoints form
1. To update HTML changes to the form, go to [`frontend/public/touchpoints.js`](https://github.com/CDCgov/prime-simplereport/blob/31a34bd03fbd60a84717b58086df3c089ff1b4c9/frontend/public/touchpoints.js) and update the [`touchpointsFormHthmlString`](https://github.com/CDCgov/prime-simplereport/blob/31a34bd03fbd60a84717b58086df3c089ff1b4c9/frontend/public/touchpoints.js#L660)

2. The best way to get the HTML string is to see a preview of the modal and then copying the modal's HTML from a inspecting the element via your web browser's dev tools.
<img width="426" alt="Screen Shot 2022-12-15 at 16 59 10" src="https://user-images.githubusercontent.com/20211771/207984879-fab695eb-9ba7-42b3-b37d-52a4b7086c3b.png">
<img width="1380" alt="Screen Shot 2022-12-15 at 17 01 10" src="https://user-images.githubusercontent.com/20211771/207985070-8f0a9773-b057-4104-b51e-eeb7552851b4.png">
