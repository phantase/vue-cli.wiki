# Welcome to the vue-cli wiki!

## How to use the image ?

### Retrieve a template and install it to your local directory

`docker run –it –v .:/code –p "8080:8080" –rm ftertre/vue-cli vue init webpack-simple my-project`

_Please not that in some case, you will have to write the full path of your directory to mount the volum_

### Install the template to your local directory 

`docker run –it –v .:/code –p "8080:8080" –rm ftertre/vue-cli npm install`

_Same remark as before, you will maybe have to write the full path, and otherwise, you will have to navigate to the directory where your template has been initiated_

### Run the dev server

`docker run –it –v .:/code –p "8080:8080" –rm ftertre/vue-cli npm run dev`

_Same remark... And it seems that hot reload doesn't work in this case, maybe due to a limitation of Docker, it will be investigated_