# Reconstructing a Cloud Attack with Splunk


1. What are the benefits of a forward proxy?

* **To avoid state or institutional browsing restrictions** – Some governments, schools, and other organizations use firewalls to give their users access to a limited version of the Internet. A forward proxy can be used to get around these restrictions, as they let the user connect to the proxy rather than directly to the sites they are visiting.
* **To block access to certain content** – Proxies can also be set up to block a group of users from accessing certain sites. For example, a school network might be configured to connect to the web through a proxy which enables content filtering rules, refusing to forward responses from Facebook and other social media sites.
* **To protect their identity online** – In some cases, regular Internet users simply desire increased anonymity online, but in other cases, Internet users live in places where the government can impose serious consequences for political dissidents. Criticizing the government in a web forum or on social media can lead to fines or imprisonment for these users. If one of these dissidents uses a forward proxy to connect to a website where they post politically sensitive comments, the IP address used to post the comments will be harder to trace back to the dissident. Only the IP address of the proxy server will be visible.

2. Explain the differences between a forward and a reverse proxy?

* A forward proxy, often called a proxy, proxy server, or web proxy, is a server that sits in front of a group of client machines. When those computers make requests to sites and services on the Internet, the proxy server intercepts those requests and then communicates with web servers on behalf of those clients, like a middleman.

* A reverse proxy is a server that sits in front of one or more web servers, intercepting requests from clients. This is different from a forward proxy, where the proxy sits in front of the clients. With a reverse proxy, when clients send requests to the origin server of a website, those requests are intercepted at the network edge by the reverse proxy server. The reverse proxy server will then send requests to and receive responses from the origin server.

* The difference between a forward and reverse proxy is subtle but important. A simplified way to sum it up would be to say that a forward proxy sits in front of a client and ensures that no origin server ever communicates directly with that specific client. On the other hand, a reverse proxy sits in front of an origin server and ensures that no client ever communicates directly with that origin server.

3. Explain to your manager why your organization might benefit from implementing a reverse proxy?

* A reverse proxy can provide numerous advantages in terms of performance, scalability, security, and flexibility. Here are some key reasons why we can benefit from implementing a reverse proxy:

1. **Load Balancing:** A reverse proxy can distribute incoming client requests across multiple backend servers. By intelligently balancing the load, we can achieve better performance, ensure high availability, and prevent any single server from being overwhelmed by excessive traffic. This helps us handle increased user demands and scale our infrastructure as our organization grows.

2. **Improved Performance:** With a reverse proxy, we can implement caching mechanisms to store and serve frequently accessed static content. This reduces the load on backend servers and improves response times for clients. By minimizing the need for server-side processing, we can deliver content faster and provide a better user experience.

3. **Enhanced Security:** The reverse proxy acts as a shield between the internet and our backend servers. It can provide an additional layer of security by performing functions such as SSL/TLS termination, DDoS protection, and Web Application Firewall (WAF). These features help protect our servers from direct exposure to potential threats, ensuring the integrity and confidentiality of our data.

4. **Scalability and Flexibility:** As our organization grows, we may need to add or modify backend servers to handle increased traffic or introduce new services. A reverse proxy simplifies the management of these server changes by allowing us to add or remove backend servers without impacting clients. It provides a centralized point for managing routing rules and adapting to evolving business needs.

5. **Simplified Infrastructure:** By consolidating incoming client requests at a reverse proxy, we can streamline our infrastructure architecture. This allows us to reduce the number of public-facing IP addresses and consolidate SSL certificates. Furthermore, we can abstract the complexity of our backend infrastructure from clients, providing a more cohesive and secure environment.

6. **Application Layer Functionality:** Reverse proxies often provide advanced features at the application layer, such as URL rewriting, header manipulation, and content filtering. These capabilities allow us to customize and optimize the flow of traffic to meet our specific requirements. We can implement rules and policies to control access, filter out malicious content, or provide additional services to clients.