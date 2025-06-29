# Securityopdracht 4

## Overzicht
Deze Laravel applicatie bevat een innovatieve beveiligingsimplementatie met audit logging en toegangscontrole. Audit logs worden automatisch bijgehouden bij belangrijke acties. Alleen beheerders kunnen deze logs bekijken.

## Installatie
1. Clone deze repository
  
2. Start de server met
   php artisan serve en voer de nodige commands uit zoals composer installeren enz.

## Functionaliteit
- **Audit logging:** Belangrijke acties worden gelogd in de database.
- **Toegangscontrole:** Alleen ingelogde beheerders kunnen de audit logs bekijken.

## Audit logs bekijken
- Ga naar de route `/audit-logs`.
- Je ziet een tabel met alle audit logs.
- Je moet ingelogd zijn als beheerder om deze pagina te kunnen zien. Niet beheerders krijgen geen toegang.

## Code en uitleg

### AuditLog model
```php
class AuditLog extends Model {
    protected $fillable = ['user_id', 'action', 'ip_address', 'details'];
    public function user() {
        return $this->belongsTo(User::class);
    }
}
```
Het AuditLog model bepaalt welke velden gelogd worden en legt de relatie met de gebruiker vast.

### AuditLog migratie
```php
Schema::create('audit_logs', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->string('action');
    $table->ipAddress('ip_address');
    $table->text('details')->nullable();
    $table->timestamps();
});
```
De migratie maakt de database tabel aan waarin de audit logs worden opgeslagen.

### AuditLog aanmaken in een service of controller
```php
AuditLog::create([
    'user_id' => auth()->id(),
    'action' => 'login',
    'ip_address' => request()->ip(),
    'details' => 'User logged in',
]);
```
Met deze code wordt een nieuwe audit log aangemaakt wanneer een belangrijke actie plaatsvindt.

### Alleen beheerders toegang geven tot audit logs (voorbeeld in controller)
```php
public function index()
{
    if (!auth()->user() || !auth()->user()->is_admin) {
        abort(403, 'Alleen beheerders mogen de audit logs bekijken.');
    }
    $logs = AuditLog::with('user')->latest()->paginate(10);
    return view('audit-logs.index', compact('logs'));
}
```
Dit zorgt ervoor dat alleen ingelogde beheerders de audit logs kunnen bekijken.

## Bronnen
- [Laravel Docs - Authorization](https://laravel.com/docs/12.x/authorization)
- [OWASP Logging](https://owasp.org/www-community/Logging)
