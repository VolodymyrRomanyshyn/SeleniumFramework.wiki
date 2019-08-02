# Welcome to the SeleniumFramework wiki!

***
## PageObject examples:

public class LoginPage : BasePage, ILoad
    {
        [Id("UserName")] public TextInputField UserName;
        [Id("Password")] public TextInputField Password;
        [Id("btnLogin")] public Button Login;

        public LoginPage() : base(new BaseDriver(FHOSettings.PageSettings), "http://youraddress.here")
        {
        }

        public bool IsLoaded() =>
            UserName.IsVisible() &&
            Password.IsVisible() &&
            Login.IsVisible();

        public IBasePage CorrectLogin(FHOUser user)
        {
            UserName.SendString(user.UserName);
            Password.SendString(user.Password);
            Login.Click();
            return Page<FHOHomePage>();
        }
    }
