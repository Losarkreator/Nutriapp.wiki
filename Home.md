Ejemplo de cómo decodificar un json local

MODELO
struct IngredientModel: Decodable, Identifiable {
    let id: Int
    let name: String
    var calorias: Int
}
struct JSONData: Decodable {
    let ingredients: [IngredientModel]
}


VIEW MODEL
class ViewModel: ObservableObject {
    @Published var ingredientList = [IngredientModel]()
    
    func getData() {
        if let url = Bundle.main.url(forResource: "ingredients", withExtension: "json"),
           let data = try? Data(contentsOf: url) {
            let decoder = JSONDecoder()
            if let jsonData = try? decoder.decode(JSONData.self, from: data) {
                ingredientList = jsonData.ingredients
//                print(ingredientList)
            }
        } else {
            print("Json no encontrado")
        }
    }
}


VISTA
struct ListView: View {
    @ObservedObject var model = ViewModel()
    
    var body: some View {
        List(model.ingredientList) { item in
//            Text(item.name)
            RowView(ingredient: item)
        }
    }
    
    init() {
        model.getData()
    }
}
