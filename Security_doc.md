# Security management in EcoReleve :

In EcoRelevé, security is managed through a security object implementing <strong>IAuthentificationpolicy</strong> interface which permits to observe Pyramid authentication. Here it expects to read a cookie which should contain a JSON WEB TOKEN with the connected user’s roles information.
<ol>
<li> When a request is sent, the first step consists in verifying the presence of a valid cookie thanks to the <strong>unauthenticated_userid</strong> method, which will then return the cookie’s content. </li>

<li> After that, the cookie’s content can be verified by the <strong>authenticated_userid</strong> method through a comparison with data base’s information at the time of the request.</li>

<li> According to the action requested (read, create, update, delete), Pyramid compares the roles sent by the function <strong>effective_principals</strong> with the ones needed to perform the action. If the roles’ fitting condition is fulfilled, the request can try to carry out the action (depending on other potential constraints).</li>
</ol>