**Overview:**  
In this cycle, we have built and tested a basic version of what will become our final web interface, and made some major changes to the backend, as well as a few minor changes and some related bugfixes to the endpoint agent.

**Specific Tools Used and Implementation:**  
The management implementation, as discussed, is largely written by Anthropic’s Claude, and I asked it to pick a UI toolkit that allows for ease of development and stability/standardization. It chose to use [Node.JS](http://Node.JS) and Vite, and it is using a fairly minimal CSS stack with color accents taken from the royalty-free Capybara SVG that I found as a logo. 

In the process of developing the management UI to this state, I realized that we would need to have the hosts receive the “inventory” task on a periodic basis in order to have updated overview information in the UI. So, I added a “cron” system to the backend API, which allows you to set and change how often the backend will assign the inventory task to all hosts, and exposed API routes so that the settings page in the UI makes this option configurable.

**Proof of Work/Documentation:**

This window shows all three components of the Herd system being run at the same time on the local device for testing purposes.
<img width="1248" height="834" alt="image" src="https://github.com/user-attachments/assets/66a6193d-35e1-4707-9f82-1f9faf79a633" />

This is the management UI homepage, showing you the inventoried hosts, their status, and number of tasks completed. We also have checkboxes, so that multiple hosts can be selected for a task, and you can click on the tickbox by “Agents” to dispatch to all hosts.  
<img width="1244" height="256" alt="image" src="https://github.com/user-attachments/assets/91f471f0-d18b-4759-bfe1-923986ba48d4" />

The settings tab, for now, allows you to configure how often the “inventory” task, which refreshes the memory and disk usage stats, is assigned, as well as allowing you to change the UI’s auto-reload value, which will let you see task results quicker if desired.  
<img width="1242" height="558" alt="image" src="https://github.com/user-attachments/assets/b40ff608-f4ff-47eb-b88b-d223843fa65e" />


This view in the management UI shows a particular endpoint’s current status, using the automatically dispatched “inventory” task. **Note: I am not sure at this point why Artix Linux does not respond for disk space in use, my personal PC was previously Arch Linux which did work fine….**  
<img width="1132" height="420" alt="image" src="https://github.com/user-attachments/assets/14296c38-0920-433d-bbf5-b5731601e385" />


This is how the UI looks after submitting a `syscall` task with the argument `pwd`  
<img width="1246" height="508" alt="image" src="https://github.com/user-attachments/assets/480a6ea7-785b-452f-9397-fe204f3aafcc" />

When the task is complete, you can click on its ID to open a dropdown with the stdout, if any is returned.  
<img width="1234" height="576" alt="image" src="https://github.com/user-attachments/assets/2c149395-0c46-4648-9856-bf6e186613e9" />
