## Setup Requirements
Visual Studio Code
> Extensions:
>> * Nuxt/Vue
>> * JSON

[Github Desktop](https://desktop.github.com/)

NodeJs *(TLS)*

[Yarn](https://yarnpkg.com/getting-started)

Slack for Desktop and (optional) Phone 
> [Download (Windows)](https://slack.com/downloads/windows)

## Security
1. All API keys must be stored locally in the .env file and the .env file must be ignored when committing to a branch
2. All API keys must be requested for use
3. All MongoDB modifications must be planned and approved *(via team meeting)*
4. All production commits must be approved and pass development checks

## Tutorials & Documentation
* Axios
> * [Documentation](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjlhI6Q5-L4AhWIM1kFHSsRAFUQFnoECA0QAQ&url=https%3A%2F%2Faxios-http.com%2Fdocs%2Fintro&usg=AOvVaw2PvxnspIDjCBDuIKnZiFWo) 
* Bulma
> * [Documentation](https://bulma.io/documentation/)
* ExpressJs
> * [Documentation](https://expressjs.com/)
* Oruga UI
> * [Documentation](https://oruga.io/documentation/)
* MDI (Material Design Icons)
> * [Documentation & Icon Look Up](https://materialdesignicons.com/)
* MongoDB
> * [Documentation](https://www.mongodb.com/docs/)
* NUXT2 *(frontend)*: 
> * [Documentaion](https://nuxtjs.org/docs/get-started/)
> * [Nuxt JS Crash Course](https://www.youtube.com/watch?v=ltzlhAxJr74)
* SCSS
> * [Documentation](https://sass-lang.com/documentation/syntax)
* Yarn *(package manager)*:
> * [Documentation](https://yarnpkg.com/getting-started)



## Git _(Github Desktop, Github.com)_
> #### Branch Hierarchy
Issues -> Branches -> Pull Request -> Production
1. All branches must be first pulled into the development branch and then tested thoroughly on the development server.
2. After a change to the development branch has been thoroughly tested, a PR(pull request) may then be created to pull into the main branch.
3. Any minor changes may be made directly to the **dev** _(development)_ branch.
4. All **major** changes, such as a new requested feature, must have their own branch.
> a. These branches must be compatible with the three main branches of the education trail repo: **dev**, **nuxt3**, and **main**.
5. ### _The following branches may not be deleted **dev**, **nuxt3**, and **main**_

> #### Making Changes
1. Before making changes (committing) always Fetch the Origin then **review** your code and push.
2. Create a pull request when you have finished a branch
3. All pull requests must be approved by both [@wesdevpro](https://github.com/wesdevpro) and [@dansmalr1527](https://github.com/dansmalr1527) and each pull request must pass an env check from Netlify and or Heroku