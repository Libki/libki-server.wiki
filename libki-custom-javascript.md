# Hide "Shutdown All" if viewing all locations

`$(document).ready(function() {
    $('.shutdown-button').hide();

    $('.nav-item').on('click', function() {
        if ($(this).children('a').first().html() === "All") {
            $('.shutdown-button').hide();
        } else {
            $('.shutdown-button').show();
        }
    });
});`