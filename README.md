<!-- Add this to your existing code for GitHub Pages compatibility -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VIP Booking System</title>
    <!-- Add base tag for relative paths -->
    <base href="/">
    <style>
        /* Your existing CSS */
    </style>
</head>
<body>
    <!-- Your existing HTML -->
    
    <script>
        // Enhanced initialization for shared environment
        function initializeApp() {
            // Check if we're in a shared environment
            const isShared = window.location.hostname !== 'localhost' && 
                            window.location.hostname !== '127.0.0.1';
            
            if (isShared) {
                // Enable additional security features
                enableSharedMode();
            }
            
            loadFromLocalStorage();
            initializeGrid();
        }

        function enableSharedMode() {
            // Add password protection for shared instances
            const storedPassword = localStorage.getItem('bookingPassword');
            if (!storedPassword) {
                setPassword();
            }
            
            // Add auto-save reminders
            setInterval(() => {
                if (hasUnsavedChanges) {
                    showSaveReminder();
                }
            }, 30000);
        }

        function setPassword() {
            const password = prompt('Set a password for this booking system:');
            if (password) {
                localStorage.setItem('bookingPassword', btoa(password));
            }
        }

        function checkAccess() {
            const storedPassword = localStorage.getItem('bookingPassword');
            if (storedPassword) {
                const enteredPassword = prompt('Enter password:');
                if (btoa(enteredPassword) !== storedPassword) {
                    alert('Invalid password');
                    return false;
                }
            }
            return true;
        }

        // Modify sensitive functions to require password
        function protectedDeleteBooking(id) {
            if (!checkAccess()) return;
            deleteBooking(id);
        }

        function protectedExportToExcel() {
            if (!checkAccess()) return;
            exportToExcel();
        }

        // Initialize when page loads
        document.addEventListener('DOMContentLoaded', initializeApp);
    </script>
</body>
</html>
