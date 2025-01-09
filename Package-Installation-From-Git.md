# Methods of Installing Python Package directly from Git

##### Table of Contents  
[Method 1](#method-1--with-symbolic-linking---e-)  

[Method 2](#method-2--direct-url)

[Method 3](#method-3--direct-url-with-tag-specification)


## Method 1 : with symbolic linking ( -e )

- within requirements file :
    ```txt
    # requirements.txt
    -e git+https://github.com/masterPiece93/google-drive-examples.git#egg=google-drive-examples
    ```

    ```sh
    pip install -r requirements.txt
    ```

- direct
    ```sh
    pip install -e git+https://github.com/masterPiece93/google-drive-examples.git#egg=google-drive-examples
    ```

output of pip-freeze command :
```
-e git+https://github.com/masterPiece93/google-drive-examples.git@7c8a56f4040e578b1dc3059a9cef321bca192cf8#egg=google_drive_examples
```

this value `7c8a56f4040e578b1dc3059a9cef321bca192cf8` in the above pip-freeze output , is the latest commit hash of the repository .

> Note : if you are mentioning `-e` , it is mandatory to attach `#egg=<your-pkg-name>` in the url .

[Usefulness of symbolic link](#benefits-of-using-symbolic-link)


## Method 2 : direct url

- within requirements file :
    ```txt
    # requirements.txt
    git+https://github.com/masterPiece93/google-drive-examples.git
    ```

    ```sh
    pip install -r requirements.txt
    ```

- direct
    ```sh
    pip install git+https://github.com/masterPiece93/google-drive-examples.git
    ```

output of freeze command :
```
google-drive-examples==1.0
```


## Method 3 : direct url with Tag Specification

- within requirements file :
    ```txt
    # requirements.txt
    git+https://github.com/masterPiece93/google-drive-examples.git@v1.0.0
    ```

    ```sh
    pip install -r requirements.txt
    ```

- direct
    ```sh
    pip install git+https://github.com/masterPiece93/google-drive-examples.git@v1.0.0
    ```

output of freeze command :
```
google-drive-examples==1.0
```

### Benefits of using symbolic links

- [youtube video](https://www.youtube.com/watch?v=c6IgzwFRf5I)

- [stackoverflow answer](https://stackoverflow.com/questions/42609943/what-is-the-use-case-for-pip-install-e)
