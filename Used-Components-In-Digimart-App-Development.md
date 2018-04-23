BUTTONS: Buttons are an essential way to interact with and navigate through an app, and should clearly communicate what action will occur after the user taps them. Buttons can consist of text and/or an icon, and can be enhanced with a wide variety of attributes. TYPES: Default Style Outline Style Clear Style Round Buttons Block Buttons Full Buttons Button Sizes Icon Buttons USAGE: <button ion-button>Button</button>

CARDS: Cards are a great way to display important pieces of content, and are quickly emerging as a core design pattern for apps. They are a great way to contain and organize information, while also setting up predictable expectations for the user. With so much content to display at once, and often so little screen real estate, cards have fast become the design pattern of choice for many companies, including the likes of Google, Twitter, and Spotify.

TYPES: Basic Cards Card Headers Card Lists Card Images Background Images Advanced Cards

USAGE: <ion-card>HI</ion-card> LISTS: Lists are used to display rows of information, such as a contact list, playlist, or menu. TYPES: Basic Lists Inset List List Dividers List Headers Icon List Avatar List Multi-line List Sliding List USAGE: <ion-list>

    <button ion-item *ngFor="let item of items" (click)="itemSelected(item)">

        {{ item }}

    </button>

</ion-list>

INPUTS:

Inputs are essential for collecting and handling user input in a secure way. They should follow styling and interaction guidelines for each platform, so that they are intuitive for users to interact with. Ionic uses Angular 2’s form library, which can be thought of as two dependent pieces, Controls, and Control Groups.

TYPES: Fixed Inline Labels Floating Labels Inline Labels Inset Labels Placeholder Labels Stacked Labels

USAGE: <ion-input type="text" value=""></ion-input>

SEARCH-BAR:

A Search bar binds to a model, and emits an input event when the model is changed.

USAGE:

<ion-searchbar (ionInput)="getItems($event)"></ion-searchbar> <ion-list>

    <ion-item *ngFor="let item of items">

        {{ item }}

    </ion-item>

</ion-list>

NAV-CONTROLLER: NavController? is the base class for navigation controller components like Nav and Tab. You use navigation controllers to navigate to pages in your app. At a basic level, a navigation controller is an array of pages representing a particular history (of a Tab for example). This array can be manipulated to navigate throughout an app by pushing and popping pages or inserting and removing them at arbitrary locations in history. The current page is the last one in the array, or the top of the stack if we think of it that way. Pushing a new page onto the top of the navigation stack causes the new page to be animated in, while popping the current page will navigate to the previous page in the stack. Unless you are using a directive like NavPush?, or need a specific NavController?, most times you will inject and use a reference to the nearest NavController? to manipulate the navigation stack. Basic usage: The simplest way to navigate through an app is to create and initialize a new nav controller using the <ion-nav> component. ion-nav extends the NavController? class. import { Component } from `@angular/core`; import { StartPage? } from './start-page';

@Component(

    template: `<ion-nav root?="rootPage"></ion-nav>`

}) class MyApp? {

    // set the rootPage to the first page we want displayed public rootPage: any = StartPage?;

    constructor(){ }

PHP

        Hypertext Preprocessor (or simply PHP) is a server-side scripting language designed for web development but also used as a general-purpose programming language. It was originally created by Rasmus Lerdorf in 1994, the PHP reference implementation is now produced by The PHP Group. PHP originally stood for Personal Home Page, but it now stands for the recursive acronym PHP: Hypertext Preprocessor.

PHP (recursive acronym for PHP: Hypertext Preprocessor) is a widely-used open source general-purpose scripting language that is especially suited for web development and can be embedded into HTML. PHP code may be embedded into HTML code, or it can be used in combination with various web template systems, web content management systems, and web frameworks. PHP code is usually processed by a PHP interpreter implemented as a module in the web server or as a Common Gateway Interface(CGI) executable. The web server combines the results of the interpreted and executed PHP code, which may be any type of data, including images, with the generated web page. PHP code may also be executed with a command-line interface (CLI) and can be used to implement standalone graphical applications. NESTED-NESTED-QUERIES: A Subquery or Inner query or a Nested query is a query within another SQL query and embedded within the WHERE clause. A subquery is used to return data that will be used in the main query as a condition to further restrict the data to be retrieved. Subqueries can be used with the SELECT, INSERT, UPDATE, and DELETE statements along with the operators like , <, >, >, <=, IN, BETWEEN, etc. There are a few rules that subqueries must follow : Subqueries must be enclosed within parentheses. A subquery can have only one column in the SELECT clause, unless multiple columns are in the main query for the subquery to compare its selected columns. An ORDER BY command cannot be used in a subquery, although the main query can use an ORDER BY. The GROUP BY command can be used to perform the same function as the ORDER BY in a subquery. Subqueries that return more than one row can only be used with multiple value operators such as the IN operator. The SELECT list cannot include any references to values that evaluate to a BLOB, ARRAY, CLOB, or NCLOB. A subquery cannot be immediately enclosed in a set function. The BETWEEN operator cannot be used with a subquery. However, the BETWEEN operator can be used with in the query.

PDO: The PHP Data Objects (PDO) extension defines a lightweight, consistent interface for accessing databases in PHP. Each database driver that implements the PDO interface can expose database-specific features as regular extension functions. Note that you cannot perform any database functions using the PDO extension by itself; you must use a database-specific PDO driver to access a database server. PDO provides a data-access abstraction layer, which means that, regardless of which database you're using, you use the same functions to issue queries and fetch data. PDO does not provide a database abstraction; it doesn't rewrite SQL or emulate missing features. PDO::FETCH_ASSOC: returns an array indexed by column name as returned in your result set PDO::FETCH_BOTH (default): returns an array indexed by both column name and 0-indexed column number as returned in your result set PDO::FETCH_BOUND: returns TRUE and assigns the values of the columns in your result set to the PHP variables to which they were bound with the PDOStatement::bindColumn() method

PDOSTATEMENT::BINDPARAM: Binds a parameter to the specified variable name Binds a PHP variable to a corresponding named or question mark placeholder in the SQL statement that was used to prepare the statement. Unlike PDOStatement::bindValue(), the variable is bound as a reference and will only be evaluated at the time that PDOStatement::execute() is called. Most parameters are input parameters, that is, parameters that are used in a read-only fashion to build up the query. Some drivers support the invocation of stored procedures that return data as output parameters, and some also as input/output parameters that both send in data and are updated to receive it. EXAMPLE: $sth->bindParam(':calories', $calories, PDO::PARAM_INT);
