# Full Service List

The MSNTV2 has various services from the ground up, allowing control over the box, right up to end-user services. <br />
This part of the wiki documents everything we've found so far.

# Core Services <br />
In general, services run on the <code>msntv.msn.com</code> domain and under several subdomains. <br />
URLs can be explicitly or wildcard "trusted" by the box, per the Internet Explorer settings in the Registry. <br />
<b> Unless a URL is explicitly trusted, there are limitations on what scripts and content can be pulled from the box! </b>

### msntv.msn.com <br />
The core URL for most of the MSNTV Services. This domain is trusted, but not usually used for features that rely on local box content.
<ul>
 Subdomains: <br />
 <code>SG1 - SG4</code> : Service Gateways for the box.<br />
 <code>mail-sg1 - mailsg4</code> : Mail Service Gateways. Used for the Mail Service.<br />
 <code>sync-sg1 - syncsg4</code> : Sync Service Gateways. Used for synchronization purposes.<br />
</ul>

<ul>
 Pages: <br />
 There is a subdirectory called <code>Pages</code> in this domain that hosts the main pages used for core functionality.<br />
 Shared contains pages that are shared across several pages/templates on the platform. <br />
 All pages were built in ASP.NET, so were provided to the box in ASPX form. <br />
 <ul>
<br />
 Known Pages: <br />
 <code>Entertainment</code><br />
 <code>Games</code><br />
 <code>Home</code><br />
 <code>Money</code><br />
 <code>MSNVideo</code><br />
 <code>News</code><br />
 <code>Radio</code><br />
 <code>Shared</code><br />
 <code>Sports</code><br />
 <code>UsingMSNTV</code><br />
 <code>Weather</code><br />
 </ul>
</ul>

<ul>
 Areas: <br />
 <code>Editorial</code>: Used for Editorial Images on pages such as News <br />
 <code>HTC</code>: Contains various HTC component files used on pages across the MSN TV Network.<br />
 <code>Images</code>: Contains various images used across the MSN TV Network to make page templated. <br />
 <code>LocalHost-1700</code>: Contains various subdirectories that host copies of the CSS, Javascript and HTC Component Files that allow the box to use the latest copies of the content without relying on local content. (Some contents are duplicated to bypass Trusted requirements) <br />
 <code>MsnVideo</code>: Mostly contains UI images for templating purposes. <br />
 <code>Shared</code>: Contains CSS, JS, HTC, and Images shared across several MSNTV2 Pages.<br />
</ul>


### trusted.msntv.msn.com<br />
The core URL for MSNTV Services that rely on the local contents of the box to provide functionality.
<ul>
 Subdomains: <br />
 <code>SG1 - SG4</code> : Service Gateways for the box. <br />
</ul>

<ul>
 Pages: <br />
 <code></code>
</ul>


### beta.msntv.msn.com<br />
Unearthed from the Internet Archives. It's believed this URL was used on Beta Firmware revisions (Nightly, etc).
<ul>
 Pages: <br />
 <code>News</code>: The only archived page is News/Handler.ashx. Nothing else has been captured yet.
</ul>


### discovery.msntv.msn.com <br />
Unearthed from the Internet Archives. Appears to be used as helpers to allow the box to "discover" contents it may be looking to use for various functionality and services. This may be MSNTV and not MSNTV2 related.
<ul>
 Pages: <br />
 <code>/DiscoveryWS/mediatags.ashx</code>: A dynamic webpage that takes in values to return results. There are a few archived responses from the server.
 <ul>
 Variables: <br />
 Variables are entered as follows: ?<code>scan</code> or <code>scriptProfile</code>, then <code>version</code>. <br />
 <code>scan</code>: <code>true</code> or <code>false</code>: Enables Scanning.<br />
 <code>version</code>: <code>versionnumber</code> Known Values: 1.0.2461.20691 and 1.0.2461.25949 <br />
 <code>scriptProfile</code>: <code>ProfileName</code> Known Values: remoteRecord <br />
 <br />
 </ul>
 <br/>

 <code>/DiscoveryWS/PassportContext.ashx</code>: A dynamic webpage that returns the Passport Connectivity data for Authentication to Passport/Windows Live.
</ul>