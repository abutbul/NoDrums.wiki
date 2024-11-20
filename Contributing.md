# Contributing to NoDrums

Thank you for your interest in contributing to NoDrums! Your contributions are vital to the project's success.

## How to Contribute

1. **Fork the Repository**: Click the "Fork" button at the top right of the [NoDrums repository](https://github.com/abutbul/NoDrums) to create your own copy.

2. **Clone Your Fork**: Clone your forked repository to your local machine:

   ```bash
   git clone https://github.com/your-username/NoDrums.git
   ```

3. **Create a Branch**: Create a new branch for your feature or bug fix:

   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make Changes**: Implement your changes in the codebase. Ensure your code adheres to the project's coding standards.

5. **Test Your Changes**: Before committing, test your changes to ensure they work as intended.

   - **Unit Tests**: Run the existing unit tests to verify that your changes do not break existing functionality.

   - **Docker Compose Test Workflow**: The repository includes a `docker-compose.yml` file with a defined `test` service to run the test suite. To use it:

     ```bash
     docker-compose run --rm test
     ```

     This command will build and run the test environment, executing the tests using `pytest` and generating a `report.xml` file. Ensure all tests pass before proceeding.

6. **Commit Your Changes**: Commit your changes with a descriptive message:

   ```bash
   git add .
   git commit -m "Add feature: your feature description"
   ```

7. **Push to Your Fork**: Push your changes to your forked repository:

   ```bash
   git push origin feature/your-feature-name
   ```

8. **Create a Pull Request**: Navigate to the original [NoDrums repository](https://github.com/abutbul/NoDrums) and click on "Pull Requests." Click "New Pull Request," select your branch, and submit your pull request with a clear description of your changes.

## Troubleshooting

If you run into issues while building or running the Docker services, here are some troubleshooting steps that might help:

1. **Clear Docker Cache**: Sometimes Docker caching can cause unexpected issues. You can clear the cache and rebuild your services by running:

   ```bash
   docker-compose build --no-cache
   ```

   This command forces Docker to rebuild the images from scratch, which can resolve issues caused by stale layers.

2. **Remove Stale Containers and Images**: If you encounter issues with Docker containers or images, you may need to remove them and start from scratch:

   ```bash
   docker-compose down --volumes
   docker system prune -af
   ```

   This will stop all running containers, remove volumes, and clean up unused images and containers.

3. **Check for Port Conflicts**: Ensure that the ports defined in `docker-compose.yml` (e.g., port 5000) are not being used by other services on your system. If there is a conflict, update the `ports` section in `docker-compose.yml`.

4. **Rebuild and Restart Services**: To rebuild and restart the application services, run:

   ```bash
   docker-compose up --build
   ```

   This will rebuild all services and start them, ensuring you have the latest changes applied.

5. **View Logs for Debugging**: If your service fails to start, you can view the logs to help debug the issue:

   ```bash
   docker-compose logs
   ```

   This will show detailed logs for all services, which can help pinpoint the problem.

## Code of Conduct

Please adhere to the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/0/code_of_conduct/) to maintain a welcoming and inclusive environment.

## Reporting Issues

If you encounter any issues or have suggestions, please open an issue in the [Issues](https://github.com/abutbul/NoDrums/issues) section with detailed information.

## Contact

For further questions, contact the repository owner through their [GitHub profile](https://github.com/abutbul).

We appreciate your contributions to NoDrums!
