**Share Content/Course**

Currently, we share only content and course.
We have two type of content.
1. Live content 
2. Unlisted content(Limited sharing).
 
**For live content/course**
* **content**- {{host}}/content/contentID
* **course**- {{host}}/course/courseID

**For Unlisted content/course/collection**
* **content**- {{host}}/unlisted/{{hash}}
* **course**- {{host}}/unlisted/{{hash}}
* **collection**- {{host}}/unlisted/{{hash}}

**Note**: hash = base64 of (type + '/' +contentId): 
type may be course, collection or content