To hide item from navigation bar whe need to make it disable and clear the tint

```
    @IBOutlet weak var saveButton: UIBarButtonItem!
    @IBOutlet weak var editButton: UIBarButtonItem!
    var edit: Bool = false

    override func viewDidLoad() {
        super.viewDidLoad()

        edit = false
        saveButton.tintColor = .clear
        saveButton.isEnabled = false
    }

    @IBAction func editProfile(_ sender: Any) {
        if(edit){
            editButton.image = UIImage(systemName: "square.and.pencil")
            saveButton.tintColor = .clear
            saveButton.isEnabled = false
            setDefaults()
        }else{
            editButton.image = UIImage(systemName: "xmark.circle")
            saveButton.tintColor = editButton.tintColor
            saveButton.isEnabled = true
        }
        edit = !edit
    }

```