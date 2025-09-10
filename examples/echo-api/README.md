# Echo API Example

This example demonstrates how to make a simple GET request to the Hoppscotch Echo API with a timestamp variable.

## Features

- GET request to `https://echo.hoppscotch.io`
- Timestamp variable set in pre-request script using `$timestamp`
- Custom header with timestamp value
- Basic response validation tests

## Usage

1. Import the `echo-api-collection.json` file into Hoppscotch
2. The pre-request script will automatically set a timestamp variable
3. The timestamp will be included in the `X-Timestamp` header
4. Run the request to see the echo response with your timestamp

## What it demonstrates

- Using predefined variables (`$timestamp`)
- Setting environment variables in pre-request scripts
- Adding custom headers with variable values
- Writing basic test scripts for response validation
