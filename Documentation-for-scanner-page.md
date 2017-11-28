# frontend Documentation
## Function: Search Image
- One search button at the bottom of the search card can let user search the image id like "1 or 2 or 3", and the responding image will shows in the right hand side card. If there are several images have same part of id, like '11 and 1'. There will be several images shows in the right hand side card. Before second research, user should press reset button first.

- One reset button at the bottom of the search card can clear the input and shows the image with id '1' in the right hand side card.



## Function: Count Image Number
- One count button at the button of the count card can count the total number of the image.
- One reset button at the button of the count card can clear the number shows in the count card. Also it can reset the image shows in the right hand side bar. 


## Function: Display Image
- At first, all of the picture can be checked by using previous and next button. After the search, it will only display images as mentioned ahead.
- Name of the image will shows in the right top of the image display card.
- Previous button will be disabled when there is no image before current image.
- Next button will be disabled when there is no image after current image.



# database Documentation

Using localhost MySQL server.
Development configuration:
- address: 127.0.0.1:3306
- username: ufse
- password voting-system
- database name: votingsystem

### Table structure
- Image Store table: 

| pictureId  | pictureAddress |
| ---------- | -------------- |
| ImageID    | ImageAddress  |
| ...         | ...           | 


# API Documentation
## getImage
#### Target URL
`ServerURL + "/download"`

#### Request
Method: `REQUEST`

###### Example
```
{
  "pictureid":"6",
  "pictureaddress":"ImageFiles/GoToWebinar000.png"
}
```
###### Fields
| Global element | Description | Type |required |
|:-------------- |:----------- | ---- | ------- |
| imageid        | The image id to search | int | required |

#### Response
Possible status: `Code: 200, 404` 
If the image id found in the database, the image address will be returned.
If the image id does not exist in the database, will return error.