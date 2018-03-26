# Adding a new project

Adding a new project is pretty straight forward and requires very little effort.

Each map that has been added to the repo should have it's own project to allow all collaborators to see what work is outstanding and what work is complete. To create your project simply go to the projects page and click the new project button. You are free to add whatever project columns you wish so long as it is understood by those collaborators working on that project.

It is good practice to also create a milestone for your project to track those issues you need to solve before the map can go into play testing. To do this go to the issues pane, select milestones then click the new milestone button.

The projects from the initial upload all use the same standard and provide a decent example of how to setup the project on the repo.

While the main reason for this repo is to allow easy collaboration between collaborators, we will also accept map requests in the form of issues. To do this simply go to the issues page and add a new issue. This will then be processed by a collaborator.

# Downloading an existing project  

Sadly GitHub does not easily allow individual files to be downloaded from a repo. Instead you have two options regarding the entire repo.

Firstly you can clone the repo in GitHub Desktop. This will bring the entire repo to your system from where you can access any project in the repo to edit them. Cloning the repo like this is more useful for collaborators as the clone will automatically track updates on the main repo when you open it in GitHub Desktop. This way your repo content will always be up to date. The downside is that you cannot delete projects. You must hold the entire repo otherwise GitHub will find conflicts.

Secondly you can download the zip archive. This is a snapshot of the repo at the time of downloading and will not automatically update. This is better for those that simply want to check the progress of a project and make some requests. Once downloaded you can unzip and remove any files you do not want, saving storage space.


# Updating a project  

Updating a project should be done through GitHub Desktop or GitBash if you're comfortable using it.

Once you have finished working on a project, you should place all the work back into the GitHub repo folder on your system then push the update. This will then be merged on the main repo thus updating the data for all. This means that multiple collaborators can work on building a map.

If you are going to work on a project, please talk to the other collaborators to clear up any conflicts of interest. Only one person should work on a project at a time otherwise one persons update will be overwritten by the other meaning lost work. We have clan discord and whatsapp so there really is no excuse for this happening.

Each map folder contains a mission for that map. In this mission you will find all the objects currently on the map. The objects are arranged in layers with each layer representing an update. If you update the map please place your new objects into their own layer and save the mission. This should then be uploaded with the rest of the repo contents when you push your update.

To get your objects into terrain builder, copy your objects layer into a fresh mission and select File->Export->Export to Terrain Builder. This will give you a list of text in a pop up box. Hit the copy button then paste the data into a .txt file. This data can then be imported into TB which will automatically add the relevant objects.

One Important note on this, use only the clan mod pack, or ideally, no mods at all. Every object from a mod that you use must be mapped correctly into TB but also adds dependencies to your map which is undesirable.