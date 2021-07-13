1. Accesses phone's gallery and camera using [expo image picker](https://docs.expo.io/versions/latest/sdk/imagepicker/)
* Checks for permissions and requests for permissions to device gallery/camera
2. Functions for addImageFromLibrary and captureImageFromCamera 
* Obtains an image, converts to [base64](https://en.wikipedia.org/wiki/Base64), a binary-to-text encoding scheme that can embed image files as textual assets
* Stores base 64 images in cloudinary
* Fetches image url and updates the corresponding collection item's image url on firestore
 