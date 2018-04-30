There are many things that I would like to continue working on with this. I had a lot of ideas that just didn't pan out when I made them in the beginning 

Here is just a bulleted list that I will dive deeper into below:
 - Choosing words and nearest neighbors to show
 - Being able to preprocess the information to manage load with ~67000 assets
 - creating mesh from the collection of points at the end
 - Making the thickness of the path at the given point proportional to how fast the point was moving a that point
 - I would've liked to add some lighting and material effects


Future Future Enhancements:
 - feeding into render engine
 - 3D printing the resulting mesh object created from the final points


### Choosing only words and nearest neighbors to show
  I really wanted to be able to have people choose words in the corpus to make a sculpture out of. What that would do is take those few words, find their nearest neighbors (most similar/least distant words), and show their paths through the t-SNE algorithm. My main problem tackling this was the fact that paths that points take through t-SNE depend on all of the other points that the algorithm is processing as well. This is because the error depends on all of the inputs and outputs and each point affects every other point when going through the algorithm. However, I cannot feed all ~67000 100 dimensional word embeddings into my program and have it run smoothly. So, I tried pre-processing all of the paths for the points into .csv files. Then the program can just read a file that corresponds to a word, and it would contain a series of 3D points that would represent it's path through the t-SNE iterations. I had trouble with this because I was originally using python to preprocess the words, and the library I was using did not allow for iterating through the algorithm in a step-by-step manner. It would go to a certain iteration, then give the output resulting points. Then every time you set a new iteration number it would have to recompute the similarity tree that the algorithm uses to find the error in clusters, which took ~3 minutes. So if I wanted to find points for iterations 1-1500. It would take 3*1500 minutes, which is too long for me to leave my computer running for.

### Creating a mesh from the paths of a <30 words
  I really wanted to make a morphing convex mesh from the moving paths of a few points. Essentially I wanted to be able to plug in a group of 3D points and have it form a solid 3D triangulated mesh from it. I found an implementation on CGAL that would do this for me: [3D triangulation](https://doc.cgal.org/latest/Triangulation_3/index.html). However, I'm not very good with C++ so I didn't really know how to go about implementing it in my program to use. I will certainly look more into it in the future and get help from the openFrameworks community. The 'connections' functionality is a stand-in for this functionality as it adds a similar semblance of volume.

### Making the thickness of the lines proportional to the point's speed at that point
  I would've liked the path lines to be a little more informational and actually show something about how the point was acting at that point. Making the thickness of the lines proportional to the speed I thought would be a good way of adding more volume to the actual sculpture part. However, if I did the mesh, then I would make a toggle between it and this as the resultant sculpture because I think that the forms would be a little too busy if they were together.

### Lighting and Materials
I think that if I had the meshes or the volumetric paths, lighting would be key in adding different color and bringing a real aesthetic to the piece. I have very little experience with this so I didn't think that I could do it in time. 