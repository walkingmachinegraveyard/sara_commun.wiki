##Links
- https://github.com/yajiemiao/pdnn
- https://www.youtube.com/watch?v=3jAqlu7HtnI&spfreload=10

##Caffe
### - [[Installation|http://caffe.berkeleyvision.org/installation.html]]
### - [[age and gender classification caffe model|http://www.openu.ac.il/home/hassner/projects/cnn_agegender/cnn_age_gender_models_and_data.0.0.2.zip]]
### - Easy start
1. make sure caffe repo is compile with make
2. current directory is caffe folder
3. create a txt file with two lines containing words "men" and "women", name labels.txt
4. for gender classification, use deploy_gender.prototxt, gender_net.caffemodel and mean.binaryproto
5. for age classification, use deploy_age.prototxt, age_net.caffemodel and mean.binaryproto
6. launch caffe classification example by giving the appropriate files as arguments in command line :
 *  -classification.bin prototxt_file caffemodel_file mean_file labels_file picture_to_classify
     
 * example :      ./build/examples/cpp_classification/classification.bin deploy_gender.prototxt gender_net.caffemodel mean.binaryproto label.txt men.jpg
