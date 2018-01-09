It took me sometime to figure out how to use this with SSR for our project, hopefully it goes to show someone.

For your component with cookies defined you only need to import CookieBannerUniversal.
Use as below
`<CookieBannerUniversal {...props} >`
`{this.props.children}`
`</CookieBannerUniversal >`

In your Client.js

`ReactDOM.render(`
        `<Provider store={store}>`
            `<CookiesProvider>`
                `<ConnectedRouter history={history} location children={routes} />`
            `</CookiesProvider>`
        `</Provider>`
        `,`
        `document.getElementById('app')`
    `);`

Server.js or boot-server.js
`const convertCookieToString = (cookieArray) => {`
`//do something to convert your array to normalized string.`
`//e.g "a=1;b=2"`
`return arrayTostring`
`}`

`const serverCookiesArray = array({'a': '1'}, {'b' : '2'} ) `

`const cookies = new Cookies(convertCookieToString(serverCookiesArray))`
 `const app = (`
            `<Provider store={store}>`
                `<CookiesProvider cookies={cookies}>`
                `<StaticRouter basename="/" context={routerContext} location={params.location.path} children={routes} />`
                `</CookiesProvider>`
           `</Provider>`
        `);`

`const render = renderToString(app)`
