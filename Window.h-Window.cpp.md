# Members:

	GLFWwindow *w_window;
	const char* w_title;
	int w_height, w_width;

	bool w_keys[MAX_KEYS];
	bool w_buttons[MAX_BUTTONS];

GLFW documentation for GLFWwindow can be located at [glfw docs](http://www.glfw.org/docs/latest/window.html)

As for the other members, w_title, w_height and w_width are implemnted here:

        w_window = glfwCreateWindow(w_width, w_height, w_title, NULL, NULL);

The glfwCreateWindow returns a newly created window as a GLFWwindow and we set our w_window member equal to 
that return value.  As for w_keys and w_buttons, they will hold true or false values to depict what key or mouse button is being used.  We do this by toggling the values of certain indexes based on values in our keycallback method.
      
       void key_callback(GLFWwindow* w_window, int key, int scancode, int action, int mods) {
	    Window* win = (Window*)glfwGetWindowUserPointer(w_window);
	    win->w_keys[key] = action != GLFW_RELEASE;
       }

We pass this function into glfwSetKeyCallback() and whenever a key is pressed, glfw will call our callback method and pass values through the parameters given.  So when a key is pressed, an integer value is passed into the (int key) parameter, and we then use that value to access an index at w_keys[key] and we set it to true as long as the action is not equal to GLFW_RELEASE.  We can then examine this chunk of function calls.

	glfwMakeContextCurrent(w_window);
	glfwSetKeyCallback(w_window, key_callback);
	glfwSetFramebufferSizeCallback(w_window, window_resize_callback);
	glfwSetWindowUserPointer(w_window, this);


