## Manage the close of a WPF application in MVVM


The request of the close can come from 2 sides: 
 - click on the X on the left corner of the main Window
 - From Inside the application, the controller.


        /// <summary>
        /// Request the close of the window (and the app because its the main window).
        /// Coming from 2 sources: action (clic) on the "X" of the window, or from the AppController. 
        /// </summary>
        protected override void OnClosing(System.ComponentModel.CancelEventArgs e)
        {
            // exec request close the window (and the app)
            ((MainVM)this.DataContext).RequestCloseWindowCmd.Execute(null);

            // if the user cancel the close of the window, cancel the operation : IsWindowClosing= False -> Cancel= True
            e.Cancel = !((MainVM)this.DataContext).IsWindowClosing;
        }
