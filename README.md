# Build React Components (Start Here)

Yooooo, wussgood. Let's build some React components for the website now.

> As a quick heads up, you guys will be building 3 different components of the website, the **About Teams Section**, the **Navigation Bar**, and a paragraphs component
>
> We'll be working on the paragraphs component in this ReadMe file. After we finish this section, you’ll each move on to implementing a component on the website. Ok glhf!

Lets go through this task list here, we should get an aiiiight looking component by the end. Ok lesgo

## 1. Set up and run a React project

Techinically, this was the very last thing we did last week, so you guys already completed this one. If you guys still have that Next.js app, you guys can start with **TODO 2**

> **(Optional) TODO 1**: Install Node.js and create a Next.js App
>
> - Check if you have Node.js installed. You can run this command in the terminal to check:
>
>   ```bash
>   node -v
>   ```
>
>   If it gives a version number back, we're chill.
>
> - Next, we run this command to make a new Next.js App. Replace "my-app" with the name for your app. Choosing the default settings is 100% fine.
>   ```bash
>   npx create-next-app@latest my-app
>   ```

> **TODO 2**: Run the app on localhost
>
> - Enter these 2 commands here, where we navigate into the app's directory and run it on the localhost development server:
>
>   ```bash
>   cd my-app
>   npm run dev
>   ```
> - In the prompt that comes up after you run those commands, you should see the link to localhost. Click on that link, and the website will now be running on a local development server. This lets you see your website changes in real time.

## 2. Understand the App Router folder structure

In our React app, we are now given a bunch of folders and files to start off with. Let's go and see which ones we will work in and if there is anything to add 👍

> **TODO 3**: See which folders are useful / not that useful, and add necessary folders
> - In the app's root directory (the top-most folder), you might see folders and files like this.
> ![Directory for app router](/img/Screenshot%202025-11-15%20001015.png "")
> Truth be told, the only folder where we should write code in will be the **app** folder. Let's navigate into the app folder now.
> ![Directory for app folder](/img/Screenshot%202025-11-15%20001940.png "")
> Note that the red-circled folders don't come built in, and they need to be added in. Go ahead and add those two folders in your own apps now.
> - The **components** folder is used to store React components. We'll be working in this folder a lot going forward
> - The **api** folder, in the Next.js framework, is where the serverless backend goes. Technically, the CAT website doesn't require a backend, so we likely won't be working with this folder at all lol


## 3. Make our first React component

Let's start developing our own component now. For this exercise, we'll be making a paragraph with a header. Here it is:

<img src="img/Screenshot%202025-11-15%20003908.png" alt="Image of paragraph" width="200"/>

The component is actually taken off of the CAT website's design, although I'm not too sure if it would be 100% kept on the website. It'll be nice to have anyway though, so let's make it.

> **TODO 4**: Make a .tsx file (aka the component)
> - Let's make a sub-component that represents a header with text. Our end goal for this component is this chunk:
>
>   <img src="img/Screenshot 2025-11-15 004638.png" alt="Image of header with text" width="200"/>
>
>   - *Btw, in the near future, we'll have a parent component that holds 3 of these subcomponents.*
> - In **/components**, create this file: "HeadingWithText.tsx". This actually isn't a great name for semantics, but we can change it in the future
> - Here is some info about what .tsx means
>   - The "t" refers to Typescript. There are also .jsx files out there, where the "j" is javascript. JSX means JavaScript XML, which is an syntax extension that combines JavaScript and HTML together. 
>   - .tsx files are all **modules**. They can export utility functions, constants, types, and even **functional components**. 
>     - A **functional component** is a special function that returns JSX syntax that turns into HTML. That sounds mega complicated, but take a look at this example down here:
>   ```typescript
>   // FunctionalComponent.tsx
>   
>   // This is a type definition for a prop. 
>   // A "prop" is the parameter/input for the functional component. A prop must be an object, and it is the one and only parameter/input
>   type ExampleProps = { name: string }
>   
>   // This is the functional component. See how the prop is used inside the returned div, and how the tsx file exports this function
>   // Btw this uses arrow syntax for functions.
>   export const ExampleFunctionalComponent = ({ name } : ExampleProps) => {
>     return <div>Hello,  {name}!</div>;
>   }
>   
>    // The tsx module is also allowed to export more things, like the following:
>     
>    // A constant
>    export const bruh_string = "bruh";
>    
>    // A utility function
>    export const log_bruh = () => {
>       console.log("bruh")
>     };
>    
>   // Types
>   export type Bruh = { bruh: string };
>   
>   // And even more functional components, although I'm not gonna write another one lol
>   ```
>     - See how the code makes it seem like the functional component basically returns a HTML element, although more happens behind the scene.
>     - This is how to access and use this functional component in other files:
>   ```typescript
>   // Import the functional component
>   import { ExampleFunctionalComponent } from './FunctionalComponent';
>   
>   // For the default tag, I can explain what it means later
>   export default function Home() {
>     return (<div>
>     {/* Here is the functional component being used. See how we add the name prop. React will go behind the scenes and put name="Lebron James" into its own object */}
>       <ExampleFunctionalComponent name="Lebron James" />
>    </div>);
>   }
>   ```
>
>   - Now, with all that being said, in "HeadingWithText.tsx", try to build the React component now. Build the functional component such that both the header and the text are customizable.
>     - For CSS styling, we'll put in the official styles in another worksession with CSS files and ***TailwindCSS**. If you guys are familiar with **flexbox** in CSS, we're gonna at least need that to build HeadingWithText. Here's a hint on how to do so using inline TailwindCSS:  
>   ```typescript
>     <div className="flex flex-col">...</div>
>   ```


> **TODO 5**: Understand what the deal is with page.tsx
> - Now that we have built the component, we have to put it into the website now. So, here is a deeper explanation on how React actually renders the pages of the website
> - In your React app, you should already see there is a **page.tsx** file in the app folder. This is actually the homepage of the website. 
> - We can make more page.tsx files for more website pages. Take a look at an example layout here.
> 
>  <img src="img/Screenshot 2025-11-16 202620.png" alt="Image of pages.tsx" width="200"/>
> 
> - See how we have to put the pages in different folders, with the name of the different pages. The home page is **not** put into its own folder.
> - If you guys want to see your component rendered, you guys can put your component in the home page. Here is an example on how to do so; it's actually exactly the same as an earlier example:
>   ```typescript
>   import { ExampleFunctionalComponent } from './FunctionalComponent';
>   
>   export default function Home() {
>     return (<div>
>       <ExampleFunctionalComponent name="Lebron James" />
>    </div>);
>   }
>   ```

> **(Optional) TODO 6**: Copy your code from your own app into the CAT website repository, and push the code
> - If we are running low on time, we can skip this part for another work session, but you guys can push the "HeadingWithText.tsx" you wrote for this section into the actual CAT website. 

## 4. Build the Navigation Bar / About Teams section
Ok, let's get into building the next components of the website. You guys will actually get free-rein on how to build the component/components; feel free to make as many / as little tsx files to make the sections.

For today's work session, we'll probably ignore the CSS styling (other than flexbox or maybe CSS grid), since idk if Erin has added you two to the Figma yet. However, if you guys want to start adding CSS now, I'll be happy to send you any styling you guys need when building.

If Erin hasn't added you two yet, here are the pictures for both the NavBar and the AboutTeams sections
> **TODO 7**: Send your Figma accounts over so Erin can add you guys
> - Thanks

> **TODO 8**: AboutTeams
> <img src="img/Screenshot 2025-11-16 204155.png" alt="Image of about teams" />

> **TODO 9**: NavBar
> <img src="img/Screenshot 2025-11-16 204244.png" alt="Image of navbar" />