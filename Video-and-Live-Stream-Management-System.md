### Project Wiki: Video and Live Stream Management System

#### Overview
The Video and Live Stream Management System is a Django-based web application that allows users to register, upload videos, manage video content, and handle live streams. The application provides functionalities for user authentication, video uploads, video listing, viewing individual videos, and deleting videos. Additionally, it supports live stream management, including adding, listing, viewing, and deleting live streams.

#### Key Features

1. **User Authentication**
   - **Registration**: Users can create accounts and log in to access the application's features.
   - **Login**: Authenticated users can log in and out.
   - **Logout**: Users can log out, and their username will be displayed on the logout success page.

2. **Video Management**
   - **Upload Video**: Users can upload video files with titles and descriptions.
   - **Video List**: A list of all uploaded videos is displayed.
   - **View Video**: Users can view individual videos.
   - **Delete Video**: Users can delete videos they have uploaded.

3. **Live Stream Management**
   - **Add Live Stream**: Users can add new live streams by providing a title, description, and stream URL.
   - **List Live Streams**: A list of all live streams is displayed.
   - **View Live Stream**: Users can view individual live streams.
   - **Delete Live Stream**: Users can delete live streams they have added.

#### User Interfaces

1. **Registration Page**: A form for users to register an account.
2. **Login Page**: A form for users to log in.
3. **Video List Page**: Displays all uploaded videos with options to view and delete each video.
4. **Upload Video Page**: A form for users to upload new videos.
5. **View Video Page**: Displays an individual video with its title and description.
6. **Confirm Delete Page**: Asks users to confirm the deletion of a video.
7. **Live Stream List Page**: Displays all live streams with options to view and delete each stream.
8. **Add Live Stream Page**: A form for users to add new live streams.
9. **View Live Stream Page**: Displays an individual live stream with its URL.

#### Models

1. **Video Model**
   - **Fields**: Title, description, upload date, video file.
   - **Database Table**: `Video_Table`

2. **Live Stream Model**
   - **Fields**: Title, description, stream URL, creation date.
   - **Database Table**: `LiveStream_Table`

#### Views

1. **Register View**: Handles user registration and redirects to the video list upon successful registration.
2. **Login View**: Built-in Django authentication view for logging in users.
3. **Logout View**: Logs out the user and displays a logout success page.
4. **Home View**: Simple view rendering the home page.
5. **Video List View**: Fetches and displays all videos.
6. **Upload Video View**: Handles video uploads and redirects to the video list upon successful upload.
7. **View Video View**: Fetches and displays a specific video.
8. **Delete Video View**: Deletes a specified video after user confirmation.
9. **Live Stream Views**: Handle adding, listing, viewing, and deleting live streams.

#### URL Routing

- **Login**: `/login/`
- **Register**: `/`
- **Video List**: `/video_list/`
- **Logout**: `/logout/`
- **Logout Success**: `/logout_success/`
- **Home**: `/`
- **Upload Video**: `/upload/`
- **View Video**: `/view/<int:video_id>/`
- **Delete Video**: `/delete/<int:video_id>/`
- **Live Stream Management**:
  - **Live Stream List**: `/live_streams/`
  - **Add Live Stream**: `/add_live_stream/`
  - **View Live Stream**: `/view_live_stream/<int:id>/`
  - **Delete Live Stream**: `/delete_live_stream/<int:id>/`

#### Database Connection

- **Database Engine**: MySQL
- **Database Name**: `redcap_database`
- **User**: `root`
- **Password**: `Dileep@9505816053`
- **Host**: `localhost`
- **Port**: `3306`

#### How to Run the Project

1. **Set Up Database**: Ensure MySQL is installed and running. Create the database with the name `redcap_database`.
2. **Install Dependencies**: Install the required Python packages using `pip install -r requirements.txt`.
3. **Run Migrations**: Apply database migrations with `python manage.py migrate`.
4. **Create Superuser**: Create a superuser account using `python manage.py createsuperuser`.
5. **Run the Server**: Start the Django development server with `python manage.py runserver`.
6. **Access the Application**: Open a web browser and go to `http://localhost:8000/`.

#### Additional Notes

- **Templates**: HTML templates are used to render the user interfaces.
- **Forms**: Django forms handle user inputs for video uploads and live stream additions.
- **Authentication**: Django's built-in authentication system manages user login and registration.

