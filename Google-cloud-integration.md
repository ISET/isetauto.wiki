At Stanford, HB set up a google cloud (gcloud) project that we use for running the docker container (pbrt-v2-spectral).  These notes describe the idea.

The work flow starts with us running the Matlab command to build the scene by incorporating the assets.  There are a variety of commands, and then we get to rtbBatchRender(). 

The rtbBatchRenderer and related commands are stored in the 'cloud' branch of RenderToolbox4 (on the RenderToolbox4 organization, not the scien fork).  This renderer calls the docker container.  

HB set the cloud branch up so that we can run multiple docker containers at once on an elastic cloud implementation, and then we harvest the results.  This all runs from grey (which has gcloud installed).  You can sign in to gcloud with your google login.  Then run gcloud init.  The process looked like this

