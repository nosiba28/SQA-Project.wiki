# Available Documentation Tools for Python

Documenting a project is crucial for maintaining code quality and ensuring that other developers can understand and contribute to the codebase. Some popular documentation tools for Python projects are:

- **Sphinx:**
  - Widely used in the Python community.
  - More powerful and flexible.
  - Supports multiple markup languages.
  - Supports extensions for customizing documentation output.
  - May find the syntax less straightforward compared to Markdown.

- **MkDocs:**
  - Simple and easy setup.
  - Widely used for small projects.
  - May be less powerful than Sphinx for large or complex projects.

- **ReadTheDocs:**
  - Integrates well with version control systems.
  - Automatically builds and updates documentation on each commit.
  - Supports various documentation formats.
  - Limited theming options compared to some other tools.

- **DjangoRest frameworks:**
  - Designed for documenting Django REST framework APIs.
  - Integrates with Swagger/OpenAPI, providing interactive API documentation.
  - Primarily focused on RESTful APIs.

# Documentation Tool Selection

The choice of a documentation tool depends on specific needs, team preferences, and project requirements. Our team has decided to use [Sphinx](link-to-sphinx-docs) for documentation, focusing on the following points that make Sphinx more suitable for our project:

- **Community Support:**
  -Since  [Sphinx](link-to-sphinx-docs)  is used by a large numbers of Python community, the community support for this documentation tool is widely available. Lots of online based tutorials, learning platforms are available for this tools. So anyone can easily learn the use of the tool within a short period and can quickly adapt with the new changes or any updates of the tool.


- **Flexibility for Medium to Large Scale Projects:**
  -Sphinx is preferable for medium to large scale projects which makes it more flexible for python project documentation. Some other documentation tools like [MkDocs](link-to-mkdocs) are not as flexible as  Sphinx. So when we will decide to move from small to medium or large scale projects then Sphinx provides more flexibility and extensibility over other documentation tools.

- **Power and Extensibility:**
  -Tools like Mkdocs may less powerful compared to Sphinx in development of python project which has complex structure. Moreover Sphinx supports multiple markup languages and is extensible with various plugins.

- **Compatibility for General Python Projects:**
  -Tools like  [DjangoRest frameworks](link-to-djangorest-docs) are specifically designed for documenting Django REST framework APIs, where Sphinx is not an API focused python documentation tool. So it is compatible to any python based project documentation.


This decision aligns with our project's goals, emphasizing community support, flexibility, power, and compatibility. Sphinx's widespread usage in the Python community and its robust features make it an ideal fit for our documentation requirements.

[link-to-sphinx-docs]: https://sphinx-doc.org/
[link-to-mkdocs]: https://www.mkdocs.org/
[link-to-djangorest-docs]: https://www.django-rest-framework.org/``

# Let’s start with Sphinx
- First of all, we have to create an docs folder in our project.
- Then we have to install as following:


![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/11.png)

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/12.png)

<br>

- Go to the > cd docs

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/13.png)

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/14.png)

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/15.png)

<br>

- Now we have to edit some certain part of conf.py:

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/16.png)

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/17.png)

<br>

- Then edit index.rst

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/18.png)

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/19.png)

<br>

- For making html doc

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/20.png)

<br>

![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/21.png)

<br>

- Then copy the path of index.html file.
- Then open this path using our browser.
- Now, the documentation is:

<br>


![](https://github.com/nosiba28/SQA-Project/blob/main/wiki_images/22.png)



