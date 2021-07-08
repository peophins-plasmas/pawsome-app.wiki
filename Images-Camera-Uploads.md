1. Accesses phone's gallery and camera using [expo image picker](https://docs.expo.io/versions/latest/sdk/imagepicker/)> 
* Checks for permissions and requests for permissions to device gallery/camera
2. Functions for addImageFromLibrary and captureImageFromCamera 
* Obtains an image, converts to base64
* Stores images in cloudinary
* Fetches image url and updates the corresponding collection item's image url on firestore
 