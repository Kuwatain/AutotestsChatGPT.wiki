### I had an idea to give ChatGPT full access to my project info instead of asking very precise questions
I tried to provide my project structure to ChatGPT and tried to consume each file info separately to give ChatGPT full context of the project.
![Screenshot 2023-01-28 021256](https://user-images.githubusercontent.com/43992248/219965169-ecd1b09e-0bf2-451f-a0c8-93f6dc55e82a.png)

### It asked me to provide more context and goals of the project
![Screenshot 2023-01-28 022201](https://user-images.githubusercontent.com/43992248/219965200-b26cc7de-dc44-4a8d-8942-804f589b2504.png)

### I tried to verify that it now undertands what I have. But unfortunatelly I figured out that there are limitation in that model. So basically it can only proceed 2048 token of context information. It rerwites new information and doesn't have access to previous one.
![Screenshot 2023-01-28 032006](https://user-images.githubusercontent.com/43992248/219965398-e893d529-e079-4f0c-8fb3-f11ff454db4b.png)

### Also tried to provide full html page but it contains more that 2048 token that are avaialbe for ChatGPT to proccess and it idea also failed.

### Worth to note that it also loses in context after page refreshing. I suppose session refreshes at this time. And ChatGPT is not able to retreive data from its own conversation since it published in interntet to which it has no access and marked as "external" and "new" source of information.


